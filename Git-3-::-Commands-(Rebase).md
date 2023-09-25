# Overview
* The Rebase Command holds the potential for utmost disaster. **Prior to using the Rebase Command I recommend duplicating your entire repo in a safe location.** It provides functionality to :
    * [Rebase Commits](#rebase-commits) (define a new parent Commit for an ordered sequence of Commits)
    * [Squash Commits](#squash-commits) (condense several Commits into one Commit)
    * [Delete Commits](#delete-commits)
* I recommend always using it in this elongated form because it avoids shorthand which could lead to misunderstanding and mistakes , it scales well into other uses (e.g. deleting Commits) , and one uses the same pattern when using the names of Branches instead of the names of Commits.
* Here is the Rebase Command in general form. 
    * ```git rebase --onto <new parent Commit> <current parent Commit> <Most recent Commit you are Rebasing>```
* Suppose you have a Project like the diagram below. We will use this diagram for the worked examples below.
    ```mermaid
    flowchart LR
        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```





# Rebase Commits
* Example R1 : Suppose you wish to incorporate the updates from Commit "B02" into the Branch "BranchC".
    * Use the Command ```git rebase --onto B02 B01 C03```. This will make Duplicates of all the Commits **after** B01 **up to and including** C03 and put them on top of B02
    ```mermaid
    flowchart LR
        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03

        B02 -->  |HEADLESS <br> BRANCH| C01_
        C01_ --> |HEADLESS <br> BRANCH| C02_
        C02_ --> |HEADLESS <br> BRANCH| C03_
    ```
    * Now you can Delete the old BranchC via ```git branch -D BranchC```
    ```mermaid
    flowchart LR
        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B02 -->  |HEADLESS <br> BRANCH| C01_
        C01_ --> |HEADLESS <br> BRANCH| C02_
        C02_ --> |HEADLESS <br> BRANCH| C03_
    ```
    * Your HEAD is already pointed at C03_ so you can name your Headless Branch with ```git branch BranchC```
    ```mermaid
    flowchart LR
        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B02 -->  |BranchC| C01_
        C01_ --> |BranchC| C02_
        C02_ --> |BranchC| C03_
    ```


* Example R2 : repeat Example R1 , but this time you want Rebase the entire Branch 
    * In this specific case the Commands are simplified. I don't recommend taking this shortcut , but you could use ```git rebase --onto B02 B01 BranchC```






# Squash Commits
* "Squashing" Commits is when you combine several Commits into one Commit. There are many situations where you may want to do this :
    * Successive Commits have comments "Finished writing code" , "Forgot to update IP addresses" , "Corrected typos" , "Ready to start testing". These are small changes. Having these changes in four separate Commits is noisy and detracts from the Project.



# Delete Commits
* Example D1
    * Suppose you want to Delete Commits B02 and B03. First run the Command ```git rebase --onto B01 B03 B05``` to duplicate B04 and B05 , then use```git branch -D BranchB``` to delete BranchB , and finally rename your Headless Branch with ```git branch BranchB``` (This works because our HEAD is currently pointed to B05_).
    ```mermaid
    flowchart LR
        M01 --> |Main| M02
        M02 --> |Main| M03

        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 -->  |BranchB| B01
        B01 -->  |BranchB| B04_
        B04_ --> |BranchB| B05_

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```