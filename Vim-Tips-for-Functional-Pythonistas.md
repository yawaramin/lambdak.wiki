I'm gathering tips and tricks for writing functional Python code here,
but these may very well be useful to all Pythonistas using Vim.

## Prettify the Source (without Modifying It)

Vim can represent specific strings as single characters. I use a Vim
plugin called
[vim-cute-python](https://github.com/yawaramin/vim-cute-python) to do
this. Some examples from my configuration:

  - `lambda`: `λ`

  - `/`: `÷`

  - `<=`: `≤`

  - `!=`: `≠`

  - etc.

To me these make the code look less cluttered. The characters carry
meaning so the code is denser to read, but it's now also less
long-winded. And, just to drive the point home, these are visible to you
only--the file on disk has the original characters, not the
representations shown on screen.

## Automatic Replacements

Vim's 'abbreviation' feature can automatically replace things you're
typing with whatever you specify. For example, I have the following in
my vimrc:

```VimL
autocmd Filetype python iabbrev \ lambda
autocmd Filetype python iabbrev (\ (lambda
autocmd Filetype python iabbrev {\ { lambda
autocmd Filetype python iabbrev [\ [ lambda
```

Whenever I type the `\` (backslash) character in Python source code, Vim
will now automatically replace it with the keyword `lambda`.

Benefits:

  - Lambdas are now just a single character to type.

  - The character is the same as the one I use in Haskell, so easier for
    muscle memory.

Drawbacks:

  - Using backslash as the line continuation character is now slightly
    more of a hassle.

  - Typing backslash inside a string is now slightly more of a hassle.

Given how much I use the `lambda` keyword, and how little the backslash
character, this is a great trade-off for me. YMMV.
