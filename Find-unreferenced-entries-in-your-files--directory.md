After a some refactoring or running `aconfmgr save` multiple times, the `files/` directory may contain files that are not referenced by the configuration. This oneliner helps finding them:

```bash
find files | sed 's_^files__g' | xargs -I{} sh -c 'grep -q "{}" *.sh || echo {}'
```

Sometimes this will report false-positives, e.g. when spaces in the config are escaped using backslashes like `aconfmgr save` generates them.