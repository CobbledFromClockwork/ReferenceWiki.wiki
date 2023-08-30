# Setting Up
## Install Vim
* Open Terminal
* Execute "vim --version" in Terminal.  If Vim is not installed , then you will receive an error and you should go to [Vim's Website](https://www.vim.org/download.php) and follow their download instructions. If Vim is already installed , then Terminal will return something like the image below :

    <img width="782" alt="Screenshot 2023-02-08 at 3 38 10 AM" src="https://user-images.githubusercontent.com/78188208/217478040-64634cd4-8599-43c6-aad5-ff5214e227d0.png">


## Types of Vim
* Decorating Vim is dependent upon what type of Vim you are using. "Type of" does not mean "Version of"!
    * Normal Terminal
    * Color Terminal
    * GUI
* **I am not sure how to determine whether one is in Normal Terminal or Color Terminal**

# Customizing
## Vim configuration File
* Vim reads a file (typically "~/.vimrc") to decorate things like the color of the text , syntax highlighting , show matching () or [] , etc.
* The file ~/.vimrc does not exist by default. You can make it with the terminal command "touch"
    * e.g. "touch ~/.vimrc"


## Color Choices
* In Vim you can run the command ":echo &t_Co" to return how many colors your terminal is supporting. Cross-reference this number with [this resource](https://vimhelp.org/syntax.txt.html#cterm-colors) to see what named colors are available to you.


## Modes
* Vim also has several "Modes" and I also don't understand how to distinguish between them.


## Decoration
### Highlight the column
* Use the command "set cursorcolumn"
* If your Terminal is set to Dark Mode , then you may not notice a difference. If this is the case , then you will have to set the colors manually which you can read about below.
### Highlight the row
* Use the command "set cursorline"
* If your Terminal is set to Dark Mode , then you may not notice a difference. If this is the case , then you will have to set the colors manually which you can read about below.
### Setting colors manually
* Use the command "highlight colorcolumn cterm=\<choice\> ctermbg=\<choice\> ctermfg=\<choice\> ctermul=\<choice\>"
    * Option "cterm" is not clear to me. Using Vim in a Color Terminal with 8 colors I see no difference between setting this to "None" versus "bold". For now I will recommend setting it to "None". More information may be available [here](https://vimhelp.org/syntax.txt.html#highlight-cterm).
    * Option "ctermbg" sets the color for the highlight
    * Option "ctermfg" sets the color for the text that is being highlighted
    * Option "ctermul" I am not clear what it does. Its use may be tied to Option "cterm"?
* For more information on color choices refer to [this section](#Color-Choices)
* When referring specifically to the situation of commands "cursorcolumn" and/or "cursorline" not producing visible results in a Color Terminal in Dark Mode , you can use the command "set termguicolors" but I don't actually understand what this does.


# My vimrc File
```
" Enable syntax highlighting
syntax enable

" Show either absolute or relative line numbers
set number relativenumber

" Vim will try to detect the type of file
filetype on

" Set tabs to have 4 spaces
set ts=4

" Expand tabs into spaces
set expandtab

" Indent when moving to the next line while writing code
set autoindent

" Vertical line at column #
:set colorcolumn=80

" When using the >> or << commands, shift lines by 4 spaces
set shiftwidth=4

" Highlight the line the cursor is currently in
set cursorline
" highlight cursorline cterm=None ctermbg=Black ctermfg=Red
highlight cursorline cterm=None ctermbg=Red ctermfg=White

" Highlight the column the cursor is currently in
set cursorcolumn
" highlight cursorcolumn cterm=None ctermbg=Black ctermfg=Red
highlight cursorcolumn cterm=None ctermbg=Red ctermfg=White

" Show the matching part of the pair for [] {} and ()
set showmatch

" Enable all Python syntax highlighting features
" let python_highlight_all = 1

" Enable folding
set foldmethod=indent
set foldlevel=99

"
```


