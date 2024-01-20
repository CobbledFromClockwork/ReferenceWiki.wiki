```
" Enable syntax highlighting
syntax enable

" Show either absolute or relative line numbers
set number relativenumber
"
" Vim will try to detect the type of file 
filetype on

" Tabs , Spaces , and Indents
let tabSize = 4
execute "set ts=".tabSize
execute "set shiftwidth=".tabSize
set expandtab
set autoindent


" Highlighting Row and Column
set cursorline
set cursorcolumn
"highlight cursorline   cterm=None       ctermbg=Black   ctermfg=Red
"highlight cursorcolumn cterm=None       ctermbg=Black   ctermfg=Red
highlight cursorline   cterm=None       ctermbg=Red     ctermfg=White
highlight cursorcolumn cterm=None       ctermbg=Red     ctermfg=White
"highlight cursorline   cterm=Inverse    ctermbg=None    ctermfg=None
"highlight cursorcolumn cterm=Inverse    ctermbg=None    ctermfg=None



" Only highlight the Row and Column in the active split
autocmd WinEnter * setlocal cursorline
autocmd WinEnter * setlocal cursorcolumn
autocmd WinLeave * setlocal nocursorline
autocmd WinLeave * setlocal nocursorcolumn



" Vertical line at column #
set colorcolumn=80
" Show the matching part of the pair for [] {} and ()
set showmatch
"
" Enable all Python syntax highlighting features
" let python_highlight_all = 1

" Enable folding
set foldmethod=indent
set foldlevel=99



" Highlight search terms
set hlsearch
highlight search cterm=None ctermbg=magenta ctermfg=White
" Ignore upper/lower-case when searching
set ignorecase
" If user inputs capital letters , then respect upper/lower-case
set smartcase

" Use autocmd to highlight the text currently under the cursor
au CursorHold * :exec 'match Search /\V\<' . expand('<cword>') . '\>/'
set updatetime=250

"
" Enable syntax highlighting
syntax enable

" Show either absolute or relative line numbers
set number relativenumber
"
" Vim will try to detect the type of file 
filetype on

" Tabs , Spaces , and Indents
let tabSize = 4
execute "set ts=".tabSize
execute "set shiftwidth=".tabSize
set expandtab
set autoindent


" Highlighting Row and Column
set cursorline
set cursorcolumn
"highlight cursorline   cterm=None       ctermbg=Black   ctermfg=Red
"highlight cursorcolumn cterm=None       ctermbg=Black   ctermfg=Red
highlight cursorline   cterm=None       ctermbg=Red     ctermfg=White
highlight cursorcolumn cterm=None       ctermbg=Red     ctermfg=White
"highlight cursorline   cterm=Inverse    ctermbg=None    ctermfg=None
"highlight cursorcolumn cterm=Inverse    ctermbg=None    ctermfg=None



" Only highlight the Row and Column in the active split
autocmd WinEnter * setlocal cursorline
autocmd WinEnter * setlocal cursorcolumn
autocmd WinLeave * setlocal nocursorline
autocmd WinLeave * setlocal nocursorcolumn



" Vertical line at column #
set colorcolumn=80
" Show the matching part of the pair for [] {} and ()
set showmatch
"
" Enable all Python syntax highlighting features
" let python_highlight_all = 1

" Enable folding
set foldmethod=indent
set foldlevel=99



" Highlight search terms
set hlsearch
highlight search cterm=None ctermbg=magenta ctermfg=White
" Ignore upper/lower-case when searching
set ignorecase
" If user inputs capital letters , then respect upper/lower-case
set smartcase

" Use autocmd to highlight the text currently under the cursor
au CursorHold * :exec 'match Search /\V\<' . expand('<cword>') . '\>/'
set updatetime=250

"
```