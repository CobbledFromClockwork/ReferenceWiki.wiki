# Setting Up
## Install Vim
* Open Terminal
* Execute ```vim --version``` in Terminal.  If Vim is not installed , then you will receive an error and you should go to [Vim's Website](https://www.vim.org/download.php) and follow their download instructions. If Vim is already installed , then Terminal will return something like the image below :

    <img width="782" alt="Screenshot 2023-02-08 at 3 38 10 AM" src="https://user-images.githubusercontent.com/78188208/217478040-64634cd4-8599-43c6-aad5-ff5214e227d0.png">


## Types of Vim
* Decorating Vim is dependent upon what type of Vim you are using. "Type of" does not mean "Version of"!
    * Normal Terminal
    * Color Terminal
    * GUI
* **I am not sure how to determine whether one is in Normal Terminal or Color Terminal , but GUI seems obvious**





# Customizing
## Vim configuration File
* Vim reads a file (typically "~/.vimrc") to decorate things like the color of the text , syntax highlighting , show matching () or [] , etc.
* The file ~/.vimrc does not exist by default. You can make it with the terminal command "touch"
    * e.g. ```touch ~/.vimrc```


## Color Choices
* In Vim you can run the command ```:echo &t_Co``` to return how many colors your terminal is supporting. Cross-reference this number with [this resource](https://vimhelp.org/syntax.txt.html#cterm-colors) to see what named colors are available to you.
* Colors may be specified by exact name (string) , integer , or (in certain applications) hexadecimal code.


## Modes
* Vim also has several "Modes" and I also don't understand how to distinguish between them.


## Searching Text in File
* When performing a search you can either search for the word currently under the cursor , or input a regular expression
    * To use the word currently under the cursor as your search term , press ```*``` to step forwards or press ```#``` to step backwards
    * To use a regular expression as your search term , use ```/<regular expression>``` to step forwards or press ```?<regular expression>``` to step backwards
* To step through the matches from your search , use ```n``` to step forwards and ```#``` to step backwards
* Use the command ```set hlsearch``` to highlight the matches from your search
* Use the command ```set ignorecase``` to input only lower-case letters and find all matches irrespective of case
* Use the command ```set smartcase``` to respect upper-case letters only when you input them in the search


## Decoration
### Highlight the Cursor's Column / Row
* Use the command ```set cursorcolumn``` to highlight the column the Cursor is currently in
* Use the command ```set cursorline``` to highlight the row the Cursor is currently in
* If your Terminal is set to Dark Mode , then you may not notice a difference. If this is the case , then you will have to set the colors manually
    * You can either use the command ```set termguicolors``` (but I don't actually understand what this command does) or individually specify colors and formatting for the column and row by using the command ```highlight <command> cterm=<choice> ctermbg=<color> ctermfg=<color> ctermul=<color>```
        * For information on what color choices are available to you refer to [this section](#Color-Choices)
        * Option "cterm" is not clear to me. Using Vim in a Color Terminal with 8 colors I see no difference between setting this to "None" versus "bold". For now , I will recommend setting it to "None". More information may be available [here](https://vimhelp.org/syntax.txt.html#highlight-cterm).
        * Option "ctermbg" sets the color for the highlight ("None" is acceptable)
        * Option "ctermfg" sets the color for the text that is being highlighted ("None" is acceptable)
        * Option "ctermul" I am not clear what it does. Its use may be tied to Option "cterm"?  ("None" is acceptable)
    * Here are some combinations of choices that I have found to be appealing
        * cterm=inverse ctermbg=None    ctermfg=None    ctermul=None
        * cterm=None    ctermbg=Black   ctermfg=Red     ctermul=None
        * cterm=None    ctermbg=Red     ctermfg=White   ctermul=None



### Tabs , Spaces , and Indentation
#### Set size of Tab
* You can set the size of the Tab character with the command ```set ts=<integer>```
#### Tabs versus Spaces
* Vim's default behavior when you press Tab is to put in (write) a Tab character.
* If you want Vim to overwrite the Tab character with the appropriate number of Space characters , then you can use the command ```set expandtab```
#### Indentation
* You can set the size (number of spaces) an indent occupies with the command ```set shiftwidth=<integer>```
    * I do not know the behavior of the indent command when ```set noexpandtab``` is the case
* Vim can automatically indent code when it recognizes certain situations (functions , etc.) with the command ```set autoindent```
    * I don't know , but I assume this requires ```filetype on``` to be active

### Line numbers
* You can show the absolute line numbers with the command ```set number```
* You can show the relative line numbers with the command ```set number relative```

### Highlight Matching Pair of Parentheticals
* Vim can automatically highlight the matching pair of parentheticals with the command ```set showmatch```

### Color Specific Column(s)
* Use the command ```set colorcolumn=<integer>```
* The default color choice is "DarkRed"




# My vimrc File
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

```




# Using Vim



