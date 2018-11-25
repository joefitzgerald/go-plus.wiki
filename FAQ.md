### Autocomplete (gocode)

#### Help! I'm not receiving autocomplete suggestions, or the only suggestion that I see is `PANIC`...

When you upgrade the version of `go` that you are using, you may also need to update `gocode` and re-create the `gocode` binary. Run `gocode close && go get -u github.com/mdempsky/gocode` and then resume typing in Atom.

This is automatically run as part of the `golang:update-tools` command, which you can invoke via the command pallete, the `Packages > go-plus` menu, or keyboard shortcut (<kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>shift</kbd> + <kbd>g</kbd>&nbsp;&nbsp;<kbd>u</kbd>).

`go-plus` will also try to detect this scenario and offer to close and update `gocode` for you. If this does not resolve the problem, you should look for open issues at [https://github.com/mdempsky/gocode/issues](https://github.com/nsf/gocode/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20panic), and optionally open a new issue if none of the open issues match your scenario.

### Tools

#### I'm having an issue with one of the tools that `go-plus` uses

Prior to filing an issue, please ensure you are running the latest version of the tools. You can do this by doing one of the following things:

* Running the `golang:update-tools` command via the [command palette](http://flight-manual.atom.io/getting-started/sections/atom-basics/#command-palette)
* Using the `Packages > Go > Update Tools` menu command
* Using the [keybinding](https://github.com/joefitzgerald/go-plus/blob/master/keymaps/go-plus.json) for `golang:update-tools` (currently <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>shift</kbd> + <kbd>g</kbd>&nbsp;&nbsp;<kbd>u</kbd>)
* Manually installing / go getting all required tools (they can be found by looking at the contents of `const goTools = new Map(...)` in https://github.com/joefitzgerald/go-plus/blob/master/lib/package-manager.js