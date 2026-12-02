# clicontract

**An agent CLI locked to a contract. Help text and real behavior have to match.**

Snapshots a CLI's help text and the effect of each flag. A later snapshot fails when a documented flag disappears or its effect changes.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_clicontract.py
```

## API

`snapshot`, `check`

## License

MIT
