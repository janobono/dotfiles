# Vim Cheat Sheet

Default keys and commands for Vim 9.1, with no plugins and no custom mappings. Where an option in [.vimrc](./.vimrc) changes what you see, it is noted.

The complete lists ship with Vim and always match your version:

| Command | Contents |
|---|---|
| `:help quickref` | Official cheat sheet, including all options |
| `:help index` | Every key in every mode |
| `:help ex-cmd-index` | Every `:` command |
| `vimtutor` (shell) | Interactive lesson (about 30 minutes) |

## Notation

- `Ctrl+x`: hold Ctrl and press x. `Ctrl+w v`: press Ctrl+w, release, then press v.
- `{motion}`, `{char}`, `{pattern}`, `{file}`: replace with your own value.
- `N`: an optional number typed first, for example `5j`.
- Keys are for Normal mode unless noted. Commands starting with `:` end with Enter.
- A **word** ends at punctuation; a **WORD** ends only at whitespace.

## Survival kit

| Keys | Action |
|---|---|
| `Esc` | Back to Normal mode |
| `i` | Start typing |
| `:w` | Save |
| `:q` / `:q!` | Quit / quit and discard changes |
| `ZZ` / `ZQ` | Save and close window / close without saving |
| `u` / `Ctrl+r` | Undo / redo |
| `/text` then `n` | Search, then next match |
| `Ctrl+c` | Interrupt a running command |
| `:vi` | Leave Ex mode, if you pressed `Q` by accident |

## 1. Entering Insert mode

| Keys | Action |
|---|---|
| `i` / `a` | Insert before / after cursor |
| `I` / `A` | Insert at first nonblank / end of line |
| `gI` | Insert in column 1 |
| `gi` | Insert where you last stopped inserting |
| `o` / `O` | New line below / above |
| `s` / `S` | Delete character / line and insert |
| `R` / `gR` | Replace mode / virtual replace mode |

## 2. Keys in Insert mode

| Keys | Action |
|---|---|
| `Esc` or `Ctrl+[` | Return to Normal mode |
| `Ctrl+o` | Run one Normal-mode command |
| `Ctrl+w` / `Ctrl+u` | Delete previous word / entered text in line |
| `Ctrl+h` / `Ctrl+j` | Backspace / new line |
| `Ctrl+t` / `Ctrl+d` | Indent / unindent line |
| `Ctrl+r {register}` | Insert register contents (`Ctrl+r +` for the clipboard) |
| `Ctrl+a` | Insert previously inserted text |
| `Ctrl+e` / `Ctrl+y` | Copy character from line below / above |
| `Ctrl+v {char}` | Insert character literally |
| `Ctrl+k {a}{b}` | Insert special character (`:digraphs` lists them) |

### Completion

| Keys | Action |
|---|---|
| `Ctrl+n` / `Ctrl+p` | Complete keyword, or next / previous match |
| `Ctrl+x Ctrl+f` | File names |
| `Ctrl+x Ctrl+l` | Whole lines |
| `Ctrl+x Ctrl+]` | Tags |
| `Ctrl+x Ctrl+k` | Dictionary words (needs `'dictionary'`) |
| `Ctrl+x s` | Spelling suggestions (needs `:set spell`) |
| `Ctrl+y` / `Ctrl+e` | Accept / cancel |

This configuration sets `completeopt=menuone,noselect`, so the menu opens with nothing selected.

## 3. Movement

### Within a line

| Keys | Action |
|---|---|
| `h` / `l` | Left / right |
| `0` / `^` / `$` | Line start / first nonblank / line end |
| `g_` | Last nonblank character |
| `N\|` | Go to column N |
| `f{char}` / `F{char}` | To character, forward / backward |
| `t{char}` / `T{char}` | Until just before character, forward / backward |
| `;` / `,` | Repeat last `f` `t` `F` `T` / in reverse |

### By word and text

| Keys | Action |
|---|---|
| `w` / `b` / `e` / `ge` | Next word / previous word / word end / previous word end |
| `W` / `B` / `E` / `gE` | Same for WORDs |
| `(` / `)` | Previous / next sentence |
| `{` / `}` | Previous / next paragraph |
| `[[` / `]]` | Previous / next section |

### By line and file

| Keys | Action |
|---|---|
| `j` / `k` | Down / up |
| `gj` / `gk` | Down / up by screen line, when wrapped |
| `+` / `-` | First nonblank of next / previous line |
| `gg` / `G` | First / last line |
| `NG` or `:N` | Go to line N |
| `N%` | Go to N percent of the file |
| `H` / `M` / `L` | Top / middle / bottom of window |

### By code structure

| Keys | Action |
|---|---|
| `%` | Matching bracket |
| `[(` / `])` | Enclosing `(` / `)` |
| `[{` / `]}` | Enclosing `{` / `}` |
| `[m` / `]m` | Previous / next method start (Java-like code) |
| `[/` / `]/` | Previous comment start / next comment end (C style) |
| `gd` / `gD` | Local / file-wide declaration (text search) |

### Scrolling

| Keys | Action |
|---|---|
| `Ctrl+d` / `Ctrl+u` | Half page down / up |
| `Ctrl+f` / `Ctrl+b` | Page down / up |
| `Ctrl+e` / `Ctrl+y` | One line down / up |
| `zz` / `zt` / `zb` | Put cursor line at center / top / bottom |
| `zh` / `zl` | Scroll left / right, when not wrapped |
| `zH` / `zL` | Scroll half a screen left / right |

Wrapping is off in this configuration; `:set wrap!` toggles it.

## 4. Jumps, marks and changes

| Keys | Action |
|---|---|
| `Ctrl+o` / `Ctrl+i` or `Tab` | Older / newer position in jump list |
| ``` `` ``` / `''` | Previous position / its line |
| `m{a-z}` | Set mark in this file |
| `m{A-Z}` | Set mark that works across files |
| `` `a `` / `'a` | Go to mark a / its line |
| `` `. `` | Last change |
| `` `" `` | Position when the file was last closed |
| `` `[ `` / `` `] `` | Start / end of last changed or yanked text |
| `` [` `` / `` ]` `` | Previous / next lowercase mark |
| `g;` / `g,` | Older / newer change |
| `:jumps` / `:marks` / `:changes` | Show the lists |
| `:delmarks a` / `:delmarks!` | Delete mark a / all lowercase marks |

## 5. Editing grammar

Combine **operator + motion** or **operator + text object**. `dw` deletes to the next word, `ciw` changes the word, `yap` yanks a paragraph. Double the operator to act on the line: `dd`, `yy`, `>>`. Add a count: `3dd`, `d2w`.

| Operator | Action |
|---|---|
| `d` / `c` / `y` | Delete / change / yank (copy) |
| `>` / `<` | Indent / unindent |
| `=` | Auto-indent |
| `gq` / `gw` | Format text / same, keeping the cursor in place |
| `g~` / `gu` / `gU` | Swap case / lowercase / uppercase |
| `g?` | Rot13 |
| `!` | Filter through a shell command |
| `zf` | Create fold |

### Text objects

Use after an operator or in Visual mode. `i` means inner, `a` includes the surroundings.

| Object | Meaning |
|---|---|
| `iw` / `aw`, `iW` / `aW` | Word, WORD |
| `is` / `as`, `ip` / `ap` | Sentence, paragraph |
| `i"` `i'` `` i` `` / `a"` `a'` `` a` `` | Quoted string |
| `i(` / `a(` or `ib` / `ab` | Parentheses |
| `i{` / `a{` or `iB` / `aB` | Braces |
| `i[` / `a[`, `i<` / `a<` | Square brackets, angle brackets |
| `it` / `at` | HTML or XML tag |
| `gn` / `gN` | Next / previous search match |

## 6. Quick edits

| Keys | Action |
|---|---|
| `x` / `X` | Delete character under / before cursor |
| `r{char}` | Replace one character |
| `dd` / `cc` / `yy` | Delete / change / yank line |
| `D` / `C` | Delete / change to end of line |
| `Y` / `y$` | Yank whole line / to end of line |
| `p` / `P` | Paste after / before cursor |
| `gp` / `gP` | Same, leaving the cursor after the text |
| `]p` / `[p` | Paste below / above with matching indent |
| `J` / `gJ` | Join lines with / without a space |
| `.` | Repeat last change |
| `~` | Swap case of character |
| `Ctrl+a` / `Ctrl+x` | Increase / decrease number |
| `>>` / `<<` / `==` | Indent / unindent / auto-indent line |
| `gg=G` | Auto-indent file |
| `xp` | Swap two characters |
| `ddp` | Swap two lines |
| `:m +1` / `:m -2` | Move line down / up |
| `:t.` | Duplicate line |
| `:sort` / `:sort u` | Sort lines / and remove duplicates |

`Ctrl+a` treats numbers with a leading zero as octal, so `007` becomes `010`.

To comment lines without a plugin: `Ctrl+v`, select down with `j`, `I`, type the marker, `Esc`. To remove: `Ctrl+v`, select the markers, `d`.

### Undo

| Keys | Action |
|---|---|
| `u` / `Ctrl+r` | Undo / redo |
| `U` | Undo all latest changes on one line |
| `g-` / `g+` | Older / newer text state, across undo branches |
| `:earlier 5m` / `:later 5m` | Go back / forward in time |
| `:undolist` | List undo branches |

`undofile` is set, so undo history survives closing the file. Vim stores it next to the file as `.name.un~`.

## 7. Visual mode

| Keys | Action |
|---|---|
| `v` / `V` / `Ctrl+v` | Select characters / lines / block |
| `gv` | Reselect previous selection |
| `o` / `O` | Move to other end / other corner of block |
| `d` / `c` / `y` | Delete / change / yank |
| `p` / `P` | Replace selection / same, keeping the register |
| `>` / `<` / `=` | Indent / unindent / auto-indent |
| `u` / `U` / `~` | Lowercase / uppercase / swap case |
| `J` / `gq` | Join / format |
| `r{char}` | Replace every character |
| `:` | Run a command on the selected lines |
| `I` / `A` | In a block: insert before / after on every line (applied on Esc) |
| `$A` | In a block: append at the end of every line |
| `Ctrl+a` / `g Ctrl+a` | Increase numbers / make an increasing sequence |

`>` and `<` end the selection; use `.` to repeat or `gv` to reselect.

## 8. Search and replace

| Keys | Action |
|---|---|
| `/{pattern}` / `?{pattern}` | Search forward / backward |
| `n` / `N` | Next / previous match |
| `*` / `#` | Search word under cursor forward / backward |
| `g*` / `g#` | Same, also matching inside longer words |
| `cgn` then `.` | Change next match, then repeat on the following one |
| `:set hlsearch` / `:noh` | Highlight matches / hide until the next search |
| `:set incsearch` | Show matches while typing |

Highlighting and incremental search are off in this configuration. Searches ignore case unless the pattern contains a capital (`ignorecase`, `smartcase`).

| Pattern | Meaning |
|---|---|
| `\c` / `\C` | Ignore / match case |
| `\<word\>` | Whole word |
| `\v` | "Very magic": fewer backslashes needed |
| `\V` | Mostly literal text |

| Command | Action |
|---|---|
| `:s/old/new/g` | Replace in line |
| `:%s/old/new/g` | Replace in file |
| `:%s/old/new/gc` | Replace with confirmation |
| `:'<,'>s/old/new/g` | Replace in selected lines (`:` in Visual mode adds the range) |
| `:%s/old//gn` | Count matches only |
| `&` / `g&` | Repeat last replacement on line / file |
| `:g/{pattern}/d` | Delete matching lines |
| `:v/{pattern}/d` | Delete lines that do not match |
| `:g/{pattern}/normal {keys}` | Run Normal-mode keys on matching lines |

## 9. Registers and macros

| Keys | Action |
|---|---|
| `"{register}` | Use a register for the next yank, delete or paste |
| `"ayy` / `"Ayy` / `"ap` | Yank line to a / append to a / paste a |
| `"+y` / `"+p` | Copy to / paste from system clipboard |
| `"0p` | Paste last yank, unaffected by deletes |
| `"_d` | Delete without saving to a register |
| `:registers` | Show registers |
| `q{a-z}` ... `q` | Record macro |
| `@{a-z}` / `@@` | Run macro / repeat it |
| `N@a` | Run macro N times |
| `@:` | Repeat last `:` command |

This configuration sets `clipboard=unnamedplus` (`unnamed` on macOS), so plain `y`, `d`, `c`, `x` and `p` already use the system clipboard. This needs a Vim built with `+clipboard`; check with `:echo has('clipboard')`.

| Register | Contents |
|---|---|
| `"` | Last delete or yank |
| `0` | Last yank |
| `1` to `9` | Recent deletes, newest first |
| `-` | Last delete smaller than a line |
| `+` / `*` | System clipboard / primary selection |
| `%` / `#` | Current / alternate file name |
| `/` / `:` / `.` | Last search / command / inserted text |
| `=` | Result of an expression |

## 10. Files

| Command | Action |
|---|---|
| `:e {file}` | Open file |
| `:e **/*part*` then Tab | Find file by part of its name |
| `:e %:h/` then Tab | Open a file next to the current one |
| `:e!` | Reload file and discard changes |
| `:w` / `:w {file}` / `:wa` | Save / save a copy / save all |
| `:saveas {file}` | Save under a new name and switch to it |
| `:up` | Save only if changed |
| `:wq` or `:x` / `:wqa` | Save and quit / save all and quit |
| `:q` / `:qa` / `:qa!` | Quit window / everything / everything, discarding changes |
| `:r {file}` / `:r !{cmd}` | Insert file / command output |
| `:browse oldfiles` | List recent files and choose one |
| `:checktime` | Check for changes made outside Vim |
| `gf` / `gF` | Open file under cursor / at its line number |
| `gx` | Open link or file with the system app |
| `Ctrl+g` | Show file name and position |
| `:pwd` / `:cd {dir}` / `:lcd {dir}` | Show / change directory / for this window only |

Swap and backup files are off, so unsaved changes are lost if Vim crashes.

### File explorer (netrw)

| Command | Action |
|---|---|
| `:Lexplore` | Toggle sidebar; files open in the other window |
| `:Explore` | Browse the current file's directory |
| `:Sexplore` / `:Vexplore` / `:Texplore` | Same in a split / vertical split / tab |

| Keys inside netrw | Action |
|---|---|
| `Enter` | Open file, or expand / collapse directory |
| `o` / `v` / `t` | Open in horizontal split / vertical split / tab |
| `p` | Preview |
| `-` | Parent directory |
| `%` / `d` | Create file / directory |
| `R` / `D` | Rename / delete |
| `gh` | Toggle hidden files |
| `i` / `I` | Change list style / toggle banner |
| `s` / `r` | Change sort order / reverse it |
| `Ctrl+l` | Refresh |
| `F1` | Help |

## 11. Buffers, windows and tabs

A buffer is an open file, a window shows a buffer, and a tab is a layout of windows.

### Buffers

| Keys | Action |
|---|---|
| `:ls` | List buffers |
| `:bn` / `:bp` | Next / previous buffer |
| `:bfirst` / `:blast` | First / last buffer |
| `Ctrl+^` | Switch to the alternate (previous) file |
| `:b {number}` / `:b {name}` | Go to buffer; part of the name is enough |
| `:bd` | Close buffer and its windows |
| `:enew` | New empty buffer |
| `:bufdo {cmd}` | Run command in every buffer |

Vim refuses to leave a modified buffer: save it, add `!` to discard the changes, or run `:set hidden` to keep them in the background.

### Windows

| Keys | Action |
|---|---|
| `Ctrl+w s` / `Ctrl+w v` | Split horizontally / vertically |
| `:sp {file}` / `:vs {file}` | Open file in a split |
| `Ctrl+w h` `j` `k` `l` | Go left / down / up / right |
| `Ctrl+w w` / `Ctrl+w p` | Next / last used window |
| `Ctrl+w t` / `Ctrl+w b` | Top / bottom window |
| `Ctrl+w c` / `Ctrl+w q` | Close window / quit window |
| `Ctrl+w o` | Close all other windows |
| `Ctrl+w =` | Make all windows equal |
| `Ctrl+w +` / `-` | Taller / shorter (`5 Ctrl+w +` for five lines) |
| `Ctrl+w >` / `<` | Wider / narrower |
| `Ctrl+w _` / `Ctrl+w \|` | Maximum height / width |
| `Ctrl+w H` `J` `K` `L` | Move window to the left / bottom / top / right |
| `Ctrl+w x` / `Ctrl+w r` | Exchange / rotate windows |
| `Ctrl+w T` | Move window to a new tab |
| `Ctrl+w f` | Open file under cursor in a split |
| `Ctrl+w ]` | Open tag in a split |

### Tabs

| Keys | Action |
|---|---|
| `:tabnew {file}` | New tab |
| `gt` / `gT` | Next / previous tab |
| `Ngt` | Go to tab N |
| `g Tab` | Last used tab |
| `Ctrl+w gf` | Open file under cursor in a new tab |
| `:tabc` / `:tabo` | Close tab / close other tabs |
| `:tabs` / `:tabm {N}` | List tabs / move tab |

## 12. Project search and lists

Results go to the quickfix list, a list of locations you can step through.

| Command | Action |
|---|---|
| `:vimgrep /{pattern}/ **/*.go` | Search with Vim patterns |
| `:grep! -r {pattern} .` | Search with `grep`, without jumping to the first match |
| `:make` | Run the build and collect errors |
| `:copen` / `:cclose` | Open / close the list |
| `:cn` / `:cp` | Next / previous entry |
| `:cfirst` / `:clast` | First / last entry |
| `:cnf` / `:cpf` | Next / previous file |
| `:colder` / `:cnewer` | Older / newer list |
| `:cdo {cmd}` / `:cfdo {cmd}` | Run command on every entry / file |

To use ripgrep for the current session, then `:grep! {pattern}`:

```vim
:set grepprg=rg\ --vimgrep grepformat=%f:%l:%c:%m
```

The quickfix list is shared by all windows. Each window also has a location list with matching commands: `:lvimgrep`, `:lopen`, `:lnext`, `:lprevious`.

## 13. Tags and documentation

Generate a tags file with `ctags -R .` (Universal Ctags).

| Keys | Action |
|---|---|
| `Ctrl+]` / `Ctrl+t` | Go to tag / go back |
| `g]` / `g Ctrl+]` | Choose from matching tags / jump if there is only one |
| `:tn` / `:tp` | Next / previous matching tag |
| `:tag {name}` | Go to a tag by name |
| `:tags` | Show tag stack |
| `K` | Look up word under cursor (man page) |

## 14. Diff

| Keys | Action |
|---|---|
| `vim -d {a} {b}` (shell) | Compare files |
| `:diffsplit {file}` | Compare current file with another |
| `:diffthis` / `:diffoff!` | Add window to diff / turn diff off |
| `]c` / `[c` | Next / previous change |
| `do` / `dp` | Get change from / put change into the other window |
| `:diffupdate` | Refresh |

## 15. Folds

| Keys | Action |
|---|---|
| `za` / `zA` | Toggle fold / recursively |
| `zo` / `zc` | Open / close fold |
| `zO` / `zC` | Open / close recursively |
| `zR` / `zM` | Open / close all |
| `zr` / `zm` | Open / close one more level |
| `zj` / `zk` | Next fold start / previous fold end |
| `[z` / `]z` | Start / end of the open fold |
| `zf{motion}` / `zd` / `zE` | Create fold / delete fold / delete all |
| `zi` | Turn folding on or off |
| `:set foldmethod=indent` | Fold by indentation |

## 16. Spelling

| Keys | Action |
|---|---|
| `:set spell` / `:set nospell` | Turn on / off |
| `]s` / `[s` | Next / previous misspelled word |
| `z=` | Suggestions |
| `zg` / `zw` | Mark word as correct / wrong |
| `zug` / `zuw` | Undo that |

Languages are set to US English, German and Spanish. Vim offers to download missing spell files.

## 17. Command line

| Keys | Action |
|---|---|
| `Tab` / `Shift+Tab` | Complete / previous match |
| `Ctrl+d` | List completions |
| `Up` / `Down` | History entries starting with the typed text |
| `Ctrl+p` / `Ctrl+n` | Previous / next history entry |
| `Ctrl+b` / `Ctrl+e` | Start / end of line |
| `Ctrl+w` / `Ctrl+u` | Delete word / to start of line |
| `Ctrl+r {register}` | Insert register |
| `Ctrl+r Ctrl+w` | Insert word under cursor |
| `Ctrl+f` | Edit the command in a window |
| `q:` / `q/` | Open command / search history (`:q` closes it) |

| Range | Lines |
|---|---|
| `:10,20` | 10 to 20 |
| `:.` / `:$` / `:%` | Current / last / all |
| `:.,+5` | Current and next five |
| `:'<,'>` | Selection |

## 18. Terminal and shell

| Keys | Action |
|---|---|
| `:!{cmd}` | Run shell command |
| `:!git diff %` | `%` stands for the current file |
| `!!{cmd}` | Replace line with command output |
| `:%!{cmd}` | Filter whole file, for example `:%!gofmt` |
| `:term` | Open terminal in a split, ready to type |
| `Ctrl+w {key}` (terminal) | Window commands, as usual |
| `Ctrl+w N` (terminal) | Leave terminal input to scroll and copy; `i` returns |
| `Ctrl+w .` (terminal) | Send a real Ctrl+w to the shell |
| `Ctrl+z` | Suspend Vim; return with `fg` |

## 19. Help and troubleshooting

| Command | Action |
|---|---|
| `:help {topic}` | Open help |
| `:help i_CTRL-W` | Help for a key; prefix `i_` Insert, `v_` Visual, `c_` command line |
| `:help 'wrap'` | Help for an option |
| `Ctrl+]` / `Ctrl+t` | Follow help link / go back |
| `:helpgrep {pattern}` | Search all help text |
| `:map` / `:verbose nmap {key}` | List mappings / show where one was set |
| `:set {option}?` / `:set {option}&` | Show value / reset to default |
| `:messages` / `g<` | Message history / last command output |
| `:version` | Version and compiled features |
| `Ctrl+l` | Redraw screen |
| `ga` | Show character code |
| `vim --clean` (shell) | Start without configuration |

## Learn it in this order

1. Run `vimtutor` once.
2. Move with `w`, `b`, `f{char}`, `Ctrl+d`, `Ctrl+u` and `/`.
3. Edit with `ciw`, `ci"`, `dd`, `p` and `.`.
4. Find your way back with `Ctrl+o` and `Ctrl+^`.
5. Add windows (`Ctrl+w`), then registers and macros when you need them.
