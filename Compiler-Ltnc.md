# Interface

### ltn::c::Ltnc::SourcePair 
```
struct SourcePair {
    std::string sourceName;
    std::string source;
};
```
A simple pair of source code ("source") and the corresponding name ("source name") like a file name or an generic for automatic generated code.
The name has no other implications other than debug reasons. The name entered here is printed next to line number in case of errors.

### ltn::c::Ltnc:compile(...)
```
std::string compile(
    const std::vector<SourcePair> & sources,
    const CompilerSettings & settings,
    bool silent,
    bool print) const;
```
Takes source code and settings as parameters and returns human readable Litan assembly code.

| Parameter | Description                                      |
|----------|---------------------------------------------------|
| sources  | List of source code and source name e.g. filename |
| setting  | Compiler settings                                 |
| silent   | Disables all non error output                     |
| print    | Print a list of struct, types and functions       | 


