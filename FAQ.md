### autocomplete (gocode)

#### Help! The only autocomplete suggestion that I am receiving is `PANIC`...

When you upgrade the version of `go` that you are using, you need to also re-create the gocode binary. Run `gocode close && go get -u github.com/nsf/gocode` and then resume typing in Atom.

This is automatically run as part of the `golang:update-tools` command, which you can invoke via the command pallete, the `Packages > go-plus` menu, or keyboard shortcut (<kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>shift</kbd> + <kbd>g</kbd>&nbsp;&nbsp;<kbd>u</kbd>).