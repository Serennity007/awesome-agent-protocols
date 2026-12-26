# Contributing

One specification, SDK, developer tool or framework per pull request. State the protocol and revision implemented, the language/runtime, and whether the project is official or community-maintained. Link the canonical repository or specification. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Generic agent frameworks without an actual protocol implementation and unmaintained SDKs are out of scope.
