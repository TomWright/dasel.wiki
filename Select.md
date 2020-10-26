# Usage

```
dasel select -f <file> -p <json|yaml|toml> -s <selector>
```

## Arguments

### `-f`, `--file`

Specify the file to query. This is required unless you are piping in data.

### `-p`, `--parser`

Specify the parser to use when reading the file.

This is required if you are piping in data, otherwise dasel will use the given file extension to guess which parser to use.

#### Available parsers

- `json`
- `yaml`
- `toml`

### `-s`, `--selector`

Specify the selector to use.

This is required.