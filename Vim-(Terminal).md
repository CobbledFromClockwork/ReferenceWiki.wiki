### Install Vim
* Open Terminal
* Execute "vim --version" in Terminal.  If Vim is not installed , then you will receive an error and you should go to [Vim's Website](https://www.vim.org/download.php) and follow their download instructions. If Vim is already installed , then Terminal will return something like the image below :

    <img width="782" alt="Screenshot 2023-02-08 at 3 38 10 AM" src="https://user-images.githubusercontent.com/78188208/217478040-64634cd4-8599-43c6-aad5-ff5214e227d0.png">


### Vim configuration File
* Vim reads a file (typically "~/.vimrc") to decorate things like the color of the text , syntax highlighting , show matching () or [] , etc.
* The file ~/.vimrc does not exist by default. You can make it with the terminal command "touch"
    * e.g. "touch ~/.vimrc"


### Decorating Vim
* Decorating Vim is dependent upon what type of Vim you are using. "Type of" does not mean "Version of"!
    * Normal Terminal
    * Color Terminal
    * GUI
* **I am not sure how to determine whether one is in Normal Terminal or Color Terminal**
* Vim also has several "Modes" and I also don't understand how to distinguish between them.
* In Vim you can run the command ":echo &t_Co" to return how many colors your terminal is supporting. Cross-reference this number with [this resource](https://vimhelp.org/syntax.txt.html#cterm-colors) to see what named colors are available to you.


* 