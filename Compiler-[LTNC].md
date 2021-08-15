#Interface

### compile(...)
```
std::string compile(
    const std::vector<SourcePair> & sources,
    const CompilerSettings & settings,
    bool silent,
    bool print) const;
```

| Paramter | Description                                       |
|----------|---------------------------------------------------|
| sources  | List of source code and source name e.g. filename |
| setting  | Compiler settings                                 |
| silent   | Disables all non error output                     |
| print    | Print a list of struct, types and functions       | 