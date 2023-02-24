* I started working on a new computer.
* This page details the order of operations I used to set up the new computer.
* After this is "finished" (or near-enough) I **might** re-structure this into sections based on the App instead of leaving it as a chronology, but I don't know.

### Sort-Of a To-Do List
* Writing this Wiki (a.k.a. setting up AMP computer)
    * Terminal asks for my confirmation every time I "ls" a new folder
    * I don't have Terminal's command tree installed
* Synchronizing AMP computer with AKM computer
    * But should they be synchronized?
    * Maybe this wiki has a the .vimrc , .zshrc file available for download?
        * The machines have different names, so there may be inherent differences in PS1 variable
    * Using Git
        * In the terminal I think it should be easy, and bear no conflict with iCloud
        * In Xcode I wonder.  My notes in Notes say that GitHub's token was written to Keychain then Xcode got the credentials through Keychain
            * Therefore it might be possible by having duplicate keychains?
            * But there are certain settings within Xcode that I want (I think) to persist across machines.  So maybe exporting some kind of profile is a better way of doing it?
***
***



### Start the Wiki
* Started the Wiki






### Install Git in Terminal
* Open Terminal
* Keystrokes were "git --help<enter>"
* Terminal returned this pop-up.

    <img width="460" alt="Screenshot 2023-02-08 at 3 12 41 AM" src="https://user-images.githubusercontent.com/78188208/217472186-da3c43a3-82c2-4422-bdd4-aaac6c878c85.png">

* I clicked "Install".  The download & install took approximately 6 minutes.
    * What is the grammatically-correct position of the punctuation mark around the quotation marks in this instance?
* Execute "git --version" in Terminal.  Terminal returns the text below :

    > git version 2.37.1 (Apple Git-137.1)

* Git/Terminal (GiTerminal? Terminit?) has not received any credentials, though.






### Install VIM
* Open Terminal
* Execute "vim --version" in Terminal.  Terminal returns the text below :

    <img width="782" alt="Screenshot 2023-02-08 at 3 38 10 AM" src="https://user-images.githubusercontent.com/78188208/217478040-64634cd4-8599-43c6-aad5-ff5214e227d0.png">

* The file ~/.vimrc does not exist by default.






### Check Default Decoration in VIM
* Let's see the OEM graphic configuration of VIM.  Execute "vim /etc/zshrc" and we see some decoration after the end of the file, where VIM handles the User scrolling too far.

    <img width="562" alt="Screenshot 2023-02-08 at 4 02 25 AM" src="https://user-images.githubusercontent.com/78188208/217483769-d5d36bba-6610-4e2d-82f7-9bc30925d0db.png">







### Install Python in Terminal
* Open Terminal
* Execute "python --version".  Terminal returns the text below :

    > zsh: command not found: python

* Execute "python3 --version".  Terminal returns the text below :

    > Python 3.9.6





### VIM Customizations
* Open Terminal
* Execute "vim ~/.vimrc"
* Enable line numbers (hybrid/relative) by default :

    > " Line Numbers
    >
    > :set number relativenumber

    * Alternatively, one may use these commands :

        > " Line Numbers
        >
        > :set nu rnu

* Text








### zsh Customizations
* The file ~/.zshrc does not exist by default.  Without ~/.zshrc (which exists in the User's personal section of the file system) VIM defaults to /etc/zshrc.
* Open Terminal
* Make your .zshrc file
    * Execute "vim ~/.zshrc"
    * Copy the contents of /etc/zshrc into ~/.zshrc, save the file, and close the file.
* Customize your zsh prompt
    * Find the default PS1 variable and comment it out
    * I declare several variables, each a component of the prompt, and then cobble them together into the PS1 variable : 

        > userID="%n@%m"
        > 
        > userShortID="%U%F{159}<name>@<machine>%u%f "
        > 
        > threeDirectories="%F{226}%3~%f"
        >
        > twoDirectories="%F{226}%2~%f"
        >
        > oneDirectory="%F{226}%1~%f"
        >
        > userInput="%B%F{202}"
        >
        > shebang="%#"
        >
        > spacing="        "
        >
        > PS1="$userShortID $twoDirectories $spacing $shebang $userInput"

* Text




### Install Miniconda
* I downloaded "Miniconda3-latest-MacOSX-arm64.pkg" from [this link.](https://github.com/conda/conda/issues/12317)
    * This thread says Apple M2, but I installed on Apple M1 Pro
* Installer was GUI-based & gave me the option to only install on the User Account I was currently in.
* After installing I opened Terminal and it already had (<<env>>) in the prompt.



### Managing Miniconda Environments
* The location of the default Conda Environment ("base") is /Users/<username>/miniconda3
    * You can make a new Environment by executing the command "onda create -n <name> <options"
        * This new environment will be located in /Users/<username>/miniconda3/envs/<name>
    * You have the option to make the Environment somewhere else by using the option "-p" instead of "-n"
        > conda create -p </custom/path/to/env> <options>
        * Be aware :
            * This Environment will not have a name.  You will have to activate it by executing "conda activate </custom/path/to/env>", and then the path will appear in Terminal's Prompt.
            * [This link](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#specifying-a-location-for-an-environment) explains how to do this, as well as how to edit the Terminal's Prompt to shorten the path.
            * If you wish to delete this Environment you must include "-p </custom/path/to/env>" in the delete command.



### How (and Why) I Set Up My Environments
* Miniconda makes a root Environment called "base".  I like to avoid using root <anything> because I run the risk of changing something, and then maybe documentation no longer applies 1:1 (especially if I have an issue to fix).
* At this point in time I use exclusively use Miniconda for Python Environments, so I will make a Python Environment that will act as my not-exactly-default Environment.
    * What I mean by this is that when Terminal is opened, it will automatically load this Environment.
    * I can still access the root environment via the command "conda activate base" , or by repeating the command "conda deactivate" until "(base)" is shown in the Prompt.
* Make a new Environment.
    * I will make a Python Environment with some packages that I commonly use.  
    * In this way, I will have a sandbox environment I can play around in as soon as I log on.
    * Execute the command "conda create -n sandbox python=3.9 scipy numpy pandas"
* Have zsh activate this Environment upon opening Terminal:
    * Execute the command "vim ~/.zshrc"
    * At the very bottom of your .zshrc file there should be several lines of text relating to "# >>> conda initialize >>>"
    * Add a new line under "# <<< conda initialize <<<" and add the command "conda activate sandbox"
* Some oddities I noticed :
    * When I made the Environment on the M1 Pro device (while writing this section) Miniconda's "Downloading and Extracting Packages" actions happened simultaneously.  When I (later) did the same actions on my M1 device, these actions happened sequentially.
    * The M1 device is much older, installing Miniconda was via HomeBrew, and some other steps were involved as well due to the newness of Apple Silicon.