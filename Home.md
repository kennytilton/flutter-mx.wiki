Welcome to the mxflutter wiki!

### How to start clean when leftover build artifacts are suspected

```
shut down any builder

upgrade XCode

on sim:
- erase all content
- restart

in repo:
- touch puspec.yaml
- rm -rf .clojuredart
- flutter clean
- touch .dart_tool/package_config.json

now: clj -M -m cljd.build flutter
```
