### Todo

- [ ] Improve message passing to Panels and clarify `handle_event` and `rungit` functions purposes
- [ ] Create two (linked-but-) separate Pads, one for log history, and another for Author, Data and SHA1 information
- [ ] Add the "Uncommitted changes" line at the top of Log History when working copy is dirty
- [ ] Refactor `panel.py` to improve `gui.py` code
- [ ] Add a logger to log errors
- [ ] Optimize (gather) calls to ncurses `refresh()`
	> Currently each change on any panel window call a `refresh()`. A nice optimization would be to postpone the refresh to get a single `refresh()` per user action/GUI feedback
	- [x] partial. Now `refresh()` is called only once per `display()` call
- [ ] Get `--graph` work in condensed log history
- [ ] Change Windows for Pads to be able to scroll horizontally
- [ ] Why not using the [GitPython package](https://github.com/gitpython-developers/GitPython) for git comands?


### Done

- [x] Start Diff View with diff of first item of Changes automatically
- [x] Use REVERSE text for hovering, BOLD text for current state (commit/branch/tag/selected file), and fast BLINKING for selection
- [x] Diff View: fix support for directories and directory contents
- [x] Diff View: shift left window content to get a left-aligned, still-indented code
- [x] Add support for PAGE_UP/PAGE_DOWN keyboard events to scroll content window by window
- [x] Add Author, Author Date, SHA1 information to Log History
