# What is Git?

* You are probably used to 

* Git is what is called a "revision control system."  If you are a mechanical engineer, then you are probably familiar with PDM.
    * The biggest difference between Git and PDM is that Git isn't fucking garbage.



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

