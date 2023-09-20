# Introduction
## What is Git?
* "Git" is a "Revision Control System" (also referred to as "Version Control System" , "Version Control" , "Source Control" , etc.).
    * Other examples of Revision Control Systems include PDM , Subversion , etc.
## What is GitHub?
* GitHub is a service that implements Git.
* GitLab is a competing service that also implements Git.
## Why Use a Revision Control System?
* You are probably used to writing text in a File (notepad , Microsoft Word , etc.). Consider this sequence of events :
    1. Suppose you write some text then save your work. 
    2. Later you open that File and make additional changes.
    3. Eventually you decide your changes from Step 2 are bad and you want to revert the File to Step 1. You can either remember exactly what was changed and manually add/delete them , or hope the program you are writing in stores previous saves.
* Suppose our previous example is applied to something more complicated like writing a novel or coding on a large project. It is easy to imagine these situations arising :
    * You wish to revert some edits from several months ago.
    * You are working on a team and the Files on your machine need to get updated with your teammates' additions/deletions.
    * You want to work on a new idea that will require significant modifications to your Files and making new Files. The endeavor may prove fruitless and you don't want to affect the present (functioning) state of the project.
* One may try to avoid these complications by duplicating the Folder containing the Files (perhaps several times) or by duplicating the Files and appending "_YYMMDD_HHMM" to the Files' names , but these are complicated solutions and may require manually updating Variables and References within the Files themselves. You would probably have to keep yet another File containing explanations of the differences between the Files and Folders.
* Using Git allows you to keep **one** copy of the Files in question on your machine , recover old versions of Files , upload every state of your project to a server so you can access it from other machines, and much more.




# How to Use Git
* Vocabulary words will be defined in the next section. For now , read
* Your coworker invites you to a [Project](#project).
* You [Clone](#clone) the [Repo](#repository) onto your machine.
* You [Checkout](#checkout) a (Branch)[#branch] (possibly a new Branch) then edit , add , and delete some Files.
* After working for a while you decide that the state of your work is worth preserving so you (Commit)[#commit] your changes.
    * This Commit only exists in your Local Repo.
* You repeat the last 2 steps several times , and now you have several Commits.
* Your team has a Code Review meeting to examine your work. They may decide to squash some of your commits , but it is agreed that your work can be merged into the Main Branch.
* You (Pull)[#pull] the Project from the Network Repo to ensure your Main Branch is up-to-date , incorporate the feedback from the Code Review , and (Merge)[#merge] your latest Commit into the Main Branch.
* You (Push)[#push] the Project to the Network Repository and notify your team.




# Vocabulary and Commands
## Git
* Noun , A Revision Control System for electronic files frequently employed in software development.
    * “We should find a new Git-based Revision Control System for the department.”


## Git Client
* Noun , A Service which employs Git 
    * "GitHub is one of several Git Clients."


## Project
* Noun , Any compendium of computer Files , large or small , typically stored in a single folder (which may or may not have sub-folders).
    * “We are starting a new project to analyze medically complex persons.” 
    * “This project has a lot of clever implementation; it would be beneficial to study it.”


## Repository
* Noun , A Folder which contains a Project. 
    * A "Local Repository" is located on your machine
    * A "Network Repository" is located on a Networked location via a Git Client
    * “Can you please email me the URL for the repository?”
    * “Where is your local repo?”


## Commit
* Verb , The act of logging the changes you made to the files as a revision within the Revision Control System.  Usually , one will write a helpful comment describing what was changed.
    * Committing happens locally, **not on the Git Client**.  You do not need to be connected to the internet to commit your files.
    * One is able to Commit a single file, several files, or the entire local repository.
    * “I will Commit these changes after I have tested and validated the project.”
* Noun , used to refer to the comment attached to the commit.
    * “I read your Commit from last night , it was very helpful!"


## Push
* Verb , The act of updating the Git Client’s Network Repository with all of the Commits (updated Versions of the Files , new Files , deleted Files) to the Local Repository that have occurred since the last push.
    * “Now that I have tested my changes and verified the new function works as intended , I will Push my changes to GitHub.”


## Pull
* Verb , The act up updating your Local Repository with all of the Commits to the Network Repository that have occurred since your last Pull.
    * "I updated the Repo last night so make sure you Pull in the changes before you start work today."


## Clone
* Verb , The act of downloading a repository from a Git client onto your local machine.
    * One Clones when one does not have a Local Repository
    * "I really messed up my local Commit history so I'm going to delete my Repo , Clone it anew , and restart my work from yesterday."


## Rebase (but not Squashing)
* The Rebase Command holds the potential for utmost disaster. **Prior to using the Rebase Command I recommend duplicating your entire repo in a safe location.** It provides functionality to :
    * Delete Commits
    * "Squash" Commits (condense several Commits into one Commit)
    * "Rebase" Commits (define a new parent Commit for an ordered sequence of Commits)
* Here is the Rebase Command in general form. I recommend always using it in this elongated form because it avoids shorthand which could lead to misunderstanding and mistakes , it scales well into other uses (e.g. deleting Commits) , and one uses the same pattern when using the names of Branches instead of the names of Commits : ```git rebase --onto <new parent for the Commits you are Rebasing> <current parent of the Commits you are Rebasing> <Head of the Commits you are Rebasing>```
* Suppose you have a Project like the diagram below. We will present a few examples of using the Rebase Command
    ```mermaid
    flowchart LR
        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```
* Suppose it makes sense to incorporate the updates from Commit "M02" into the Branch "BranchA". The fastest way to do this is to Rebase BranchA on the Commit M02.
    * ```git rebase --onto Main~1 Main~2 BranchA```
    * ```git rebase --onto M02 M01 BranchA```
    ```mermaid
    flowchart LR
        M02 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```
* Rebasing all of BranchA to the end of Main
    * ```git rebase --onto Main M01 BranchA```
    * ```git rebase --onto Main Main~2 BranchA```
    * ```git rebase Main BranchA``` **Please note** this Command does not use the --onto Option therefore I do not recommend its use!
    ```mermaid
    flowchart LR
        M03 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```
* Deleting Commits B02 and B03
    * ```git rebase --onto BranchB~4 BranchB~2 BranchB```
    * ```git rebase --onto B01 B03 BranchB```
    ```mermaid
    flowchart LR
        M03 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```


## Squashing (Sqaushing)




# History Graphs
* Git's ```log``` command provides myriad options to display the History Graph.
    * I favor this configuration ```git log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset) %C(bold cyan)(committed: %cD)%C(reset) %C(auto)%d%C(reset)%n''          %C(white)%s%C(reset)%n''          %C(dim white)- %an <%ae> %C(reset) %C(dim white)(committer: %cn <%ce>)%C(reset)%n'```
    * For a less detailed configuration I use this command ```git log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%n'```
* You can alias these by pasting this code block in your Repo's Git Config file :
```Git Config
[log]
     graphcolors = brightred, brightgreen, brightmagenta, brightyellow
[alias]
     prettygraph = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(auto)%d%C(reset)%n''          %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%n'
     detailgraph = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset) %C(bold cyan)(committed: %cD)%C(reset) %C(auto)%d%C(reset)%n''          %C(white)%s%C(reset)%n''          %C(dim white)- %an <%ae> %C(reset) %C(dim white)(committer: %cn <%ce>)%C(reset)%n'
```
* Afterwards you can use these commands to display Commit History Trees
    * ```git prettygraph```
    * ```git detailgraph```




# Commands
## Clone
* Clones a Network Repo into your Local Filesystem
* Examples
    * ```git clone <GitHub Repo URL>``` to Clone a Network Repo into your Terminal's pwd
## Add
* Adds Files to the Stage (prior to Commit)
* Examples
    * ```git add folder1/file1.py folder2/file2.py``` to add these 2 Files to the Stage
    * ```git add .``` to add **all** Files (and deleted Files) to the Stage