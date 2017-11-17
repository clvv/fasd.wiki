Put the snippet below into your `.vimrc`. Then you can use `:Z` to cd / jump to directories.
```VimL
" Z - cd to recent / frequent directories
command! -nargs=* Z :call Z(<f-args>)
function! Z(...)
  let cmd = 'fasd -d -e printf'
  for arg in a:000
    let cmd = cmd . ' ' . arg
  endfor
  let path = system(cmd)
  if isdirectory(path)
    echo path
    exec 'cd' fnameescape(path)
  endif
endfunction
```

What? You want to open files fasd-style in Vim? Try [CtrlP](https://github.com/kien/ctrlp.vim), [FuzzyFinder](http://www.vim.org/scripts/script.php?script_id=1984), or [Command-T](https://wincent.com/products/command-t).