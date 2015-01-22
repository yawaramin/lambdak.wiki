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
autocmd Filetype python iabbrev <buffer> \ <BS>lambda
```

Whenever I type the `\` (backslash) character in Python source code, Vim
will now automatically backspace one character, and then put in the word
`lambda`.

Let me explain the reasoning behind the backspace. When you type
something like `(\`, Vim won't see that as a candidate for replacement,
because it's not a single backslash character by itself,
and so won't replace it. But if you type a space and _then_ a backslash
character, and then another space or some punctuation, then Vim _will_
replace that. So having an extra space helps Vim to recognise the
character to be replaced, but we still want to get rid of the space.

Benefits:

  - Lambdas are now just a single (or two) character(s) to type.

  - The main character is the same as the one I use in Haskell, so
    easier for muscle memory.

Drawbacks:

  - Using backslash as the line continuation character is now slightly
    more of a hassle.

  - Typing backslash inside a string is now slightly more of a hassle.

Given how much I use the `lambda` keyword, and how little the backslash
character, this is a great trade-off for me. YMMV.

