### autocomplete (gocode)

#### Help! The only autocomplete suggestion that I am receiving is `PANIC`...

When you upgrade the version of `go` that you are using, you may also need to update `gocode` and re-create the `gocode` binary. Run `gocode close && go get -u github.com/nsf/gocode` and then resume typing in Atom.

This is automatically run as part of the `golang:update-tools` command, which you can invoke via the command pallete, the `Packages > go-plus` menu, or keyboard shortcut (<kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>shift</kbd> + <kbd>g</kbd>&nbsp;&nbsp;<kbd>u</kbd>).

`go-plus` will also try to detect this scenario and offer to close and update `gocode` for you. If this does not resolve the issue for you, you should look for open issues at [https://github.com/nsf/gocode/issues](https://github.com/nsf/gocode/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20panic), and optionally open a new issue if none of the open issues match your scenario.