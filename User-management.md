Currently, aconfmgr does not manage users specially; /etc/passwd & co are treated as regular files.

This is sufficient for simple configurations, and has the benefit that changes in these files will show up in the diff when git-diff-ing a configuration after `aconfmgr save`.

This approach has some disadvantages:
- All user information is in one place, and information about system users is removed from the rest of their related configuration (related packages and files). 
- Monolithic user/group files also cannot conditionally contain some users on some systems. 
- If `/etc/shadow` is managed as-is, hashed passwords will appear in the configuration (and will be readable by all who can access the `aconfmgr` configuration).

Another approach is to take advantage of bash scripting in the `aconfmgr` configuration, and use some helpers to manage the user list.
Create `10-10-user-helpers.sh` with:

```bash
#!/bin/bash

rm -rf "$tmp_dir"/usergroups
rm -rf "$tmp_dir"/groups

# Add user to /etc/{passwd,shadow} and corresponding group.
function AddUser() {
	local username=$1
	local password=$2
	local uid=$3
	local gid=$4
	local gpassword=$5
	local desc=$6
	local home=$7
	local shell=$8
	local groups=$9

	if [[ -z "$password" ]]
	then
		FatalError 'Attempting to create user with blank password\n'
	fi

	AddGroup "$username" "$gpassword" "$gid"

	mkdir -p "$output_dir"/files/etc
	printf '%s:%s:%d:%d:%s:%s:%s\n' "$username" x "$uid" "$gid" "$desc" "$home" "$shell" >> "$output_dir"/files/etc/passwd
	printf '%s:%s:::::::\n' "$username" "$password" >> "$output_dir"/files/etc/shadow

	mkdir -p "$tmp_dir"/usergroups

	local grouparr=()
	IFS=',' read -ra grouparr <<<"$groups"

	local group
	for group in "${grouparr[@]}"
	do
		printf "%s\n" "$username" >> "$tmp_dir"/usergroups/"$group"
	done
}

# Add group to /etc/{group,gshadow}.
function AddGroup() {
	local name=$1
	local password=$2
	local gid=$3

	mkdir -p "$tmp_dir"/groups
	printf '%s:%s:%d:\n' "$name" x "$gid"    >> "$tmp_dir"/groups/group
	printf '%s:%s::\n'   "$name" "$password" >> "$tmp_dir"/groups/gshadow
}
```

Then, throughout your configuration, you can use the helpers when necessary:

```bash
AddPackage util-linux # Miscellaneous system utilities for Linux
AddUser uuidd x 68 68 x uuidd / /usr/bin/nologin ''
AddGroup rfkill x 24
```

Don't forget to create system users. E.g. for the root user:

```bash
AddUser root "$(GetPassword root)" 0 0 '' root /root /bin/bash root,bin,daemon,sys,adm,disk,wheel,log
```

Import
------

To convert your existing password/group files to the above helpers, you can use this script:

```bash
#!/bin/bash
set -euo pipefail

config_dir=~/work/aconfmgr/config
tmp_dir=tmp

function Die() {
	local fmt=$1
	shift
	printf "$fmt\n" "$@" 1>&2
	exit 1
}

rm -rf "$tmp_dir"/usergroups
mkdir -p "$tmp_dir"/usergroups

# Read group membership information

exec {fd_group}< "$config_dir"/files/etc/group
exec {fd_gshadow}< "$config_dir"/files/etc/gshadow

declare -A gpasswords

while IFS=: read -r -u $fd_group gname _ _ gmembers
do
	gmembersarr=()
	IFS=, read -ra gmembersarr <<<"$gmembers"
	for member in "${gmembersarr[@]}"
	do
		printf '%s\n' "$gname" >> "$tmp_dir"/usergroups/"$member"
	done

	IFS=: read -r -u $fd_gshadow gsname gspassword _ _
	[[ "$gname" == "$gsname" ]] || Die 'group/gshadow group name mismatch'
	gpasswords["$gname"]="$gspassword"
done

exec {fd_group}<&-
exec {fd_gshadow}<&-

# Convert users

exec {fd_passwd}< "$config_dir"/files/etc/passwd
exec {fd_shadow}< "$config_dir"/passwd/shadow

declare -A usergroups

rm -f generated-users.sh

while IFS=: read -r -u $fd_passwd username ppassword uid gid desc home shell
do
	IFS=: read -r -u $fd_shadow susername password last minage maxage pwwarn pwinact acctexp res

	[[ "$username"  == "$susername" ]] || Die 'passwd/shadow username mismatch'
	[[ "$ppassword" == x            ]] || Die '/etc/passwd password is not x'
	[[ "$uid"       =~ ^[0-9]+$     ]] || Die 'UID not numeric'
	[[ "$gid"       =~ ^[0-9]+$     ]] || Die 'UID not numeric'
	[[ "$home"      == /*           ]] || Die 'Home directory not absolute path'
	[[ "$shell"     == /*           ]] || Die 'Shell not absolute path'
	[[ "$last"      =~ ^[0-9]*$     ]] || Die 'Last password change not empty or numeric'
	[[ "$minage"    =~ ^0?$         ]] || Die 'Minimum password age not empty or 0'
	[[ "$maxage"    =~ ^(99999|)$   ]] || Die 'Maximum password age not empty or 99999'
	[[ "$pwwarn"    =~ ^7?$         ]] || Die 'Password warning period not empty or 7'
	[[ "$pwinact"   == ''           ]] || Die 'Password inactivity period not empty'
	[[ "$acctexp"   == ''           ]] || Die 'Account expiration date not empty'
	[[ "$res"       == ''           ]] || Die 'Reserved field not empty'

	groups=()
	if [[ -f "$tmp_dir"/usergroups/"$username" ]]
	then
		mapfile -t groups < "$tmp_dir"/usergroups/"$username"
	fi
	IFS=, groupstr="${groups[*]}"

	gpassword="${gpasswords[$username]}"

	env printf 'AddUser %q %q %d %d %q %q %q %q %q\n' \
		   "$username" \
		   "$password" \
		   "$uid" \
		   "$gid" \
		   "$gpassword" \
		   "$desc" \
		   "$home" \
		   "$shell" \
		   "$groupstr" \
		   >> generated-users.sh

	usergroups["$username"]="$gid"
done

if read -r -u $fd_shadow _
then
	Die 'shadow file longer than passwd file'
fi

exec {fd_passwd}<&-
exec {fd_shadow}<&-

# Convert groups

exec {fd_group}< "$config_dir"/files/etc/group
exec {fd_gshadow}< "$config_dir"/files/etc/gshadow

while IFS=: read -r -u $fd_group gname gpassword gid gmembers
do
	IFS=: read -r -u $fd_gshadow gsname gspassword gsadmins gsmembers

	[[ "$gpassword"  == x            ]] || Die '/etc/group password is not x'
	[[ "$gid"        =~ ^[0-9]+$     ]] || Die 'GID not numeric'
	[[ "$gsname"     == "$gname"     ]] || Die 'group/gshadow group name mismatch' 
	[[ "$gspassword" =~ ^(|!|!!|x)$  ]] || Die 'Group password not empty, !, !!, or x: %q' "$gspassword"
	[[ "$gsadmins"   == ''           ]] || Die 'Group administrators not empty'
	[[ "$gsmembers"  == "$gmembers"  ]] || Die 'group/gshadow group members mismatch'

	if [[ -n "${usergroups[$gname]+x}" ]]
	then
		[[ "$gid" == "${usergroups[$gname]}" ]] || Die 'User GID and user'\''s group GID mismatch'
	else
		env printf 'AddGroup %q %q %d\n' \
			   "$gname" \
			   "$gspassword" \
			   "$gid" \
			   >> generated-users.sh
	fi
done

if read -r -u $fd_gshadow _
then
	Die 'gshadow file longer than group file'
fi

exec {fd_passwd}<&-
exec {fd_shadow}<&-
```

The script will create a `generated-users.sh` file in the current directory, which you can add to your `aconfmgr` configuration.

Passwords
---------

If you plan to push your configuration repository to other machines, you may not want to keep passwords in it.
To keep passwords separate from your configuration, you can use a helper such as the following:

```bash
# Read the password from a separate file, which is not under version control.
function GetPassword() {
	local username=$1

	if [[ -f "$config_dir"/data/passwords/"$username" ]]
	then
		cat "$config_dir"/data/passwords/"$username"
	else
		# Get password from current machine
		sudo cat /etc/shadow | grep "^$username:" | cut -d : -f 2
	fi
}
```

Given a `$username`, the function will read the password from `$config_dir/data/passwords/$username` (as it appears in `/etc/shadow`).
Do not add the `passwords` directory to version control (add it to `.gitignore`).
If the file is not present, it will attempt to use the current password from the current machine, which will work if you've already manually created all pertinent users and their passwords.
