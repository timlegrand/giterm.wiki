### Todo

- [ ] Improve message passing to Panels to clarify `handle_event` and `rungit` functions purposes
- [ ] Create two (linked-but-) separate Pads, one for log history, and another for Author, Data and SHA1 information so:
    - both panels scroll as one
    - left panel shows Commit Message (left-aligned, right-truncated)
    - right panel shows Author, Date and SHA1 information (left-aligned, right-truncated)
    - we could also create 4 panels (Commit Message, Author, Date and SHA1)
- [ ] Add the "Uncommitted changes" line at the top of `Log History` when working copy is dirty
- [ ] Add a logger to log:
    - executed git commands
    - errors associated to raised exceptions
- [ ] Optimize (gather) `curses.refresh()` calls
	> Currently each change on any panel window call a `refresh()`. A nice optimization would be to postpone the refresh to get a single `refresh()` per GUI feedback
	- [x] partially done. Now `refresh()` is called only once per `display()` call
- [ ] Get `--graph` work in condensed log history. How to display a piece of graph on a single character? Seems impossible without a dedicated font. Anybody knows how to create/embed/use such a font in a Python/curses program?
- [ ] Change `Windows` for `Pads` so we can to scroll horizontally
- [ ] Why not using the [GitPython package](https://github.com/gitpython-developers/GitPython) for git commands?
- [ ] Use REVERSE text for hovering, BOLD text for current state (commit/branch/tag/selected file), and fast BLINKING for selection
- [ ] Evaluate [urwid](http://urwid.org/index.html) as a replacement for `curses` in the goal of easing panel management, event handling and inter-panel communications

### Done

- [x] On Giterm start: find and locate Giterm at working copy root to handle Git root-relative paths correctly (we could `cd` to `git rev-parse --show-toplevel`)
- [x] Diff View: initialize Diff View with content of first item from Changes list 
- [x] Diff View: fix support for directories and directory contents
- [x] Diff View: shift left window content to reduce alinea to the bare minimum, while keeping code indentation
- [x] Add support for PAGE_UP/PAGE_DOWN keyboard events to scroll content window by window
- [x] Add Author, Author Date, SHA1 information to Log History's Commit information
