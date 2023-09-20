# What is Git?
* "Git" is a "Revision Control System" (also referred to as "Version Control System" , "Version Control" , "Source Control" , etc.).
    * Other examples of Revision Control Systems include PDM , Subversion , etc.




# What is GitHub?
* GitHub is a service that implements Git.
* GitLab is a competing service that also implements Git.




# Why Use a Revision Control System?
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
