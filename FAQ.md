## Frequently Asked Questions

### Autocomplete (gocode)

*Help! The only autocomplete suggestion that I am receiving is `PANIC`...*

When you upgrade the version of `go` that you are using, you need to also re-create the gocode binary. Run `gocode close && go get -u github.com/nsf/gocode` and then resume typing in Atom.