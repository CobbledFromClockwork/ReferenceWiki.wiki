# Overview
* The Rebase Command holds the potential for utmost disaster. **Prior to using the Rebase Command I recommend duplicating your entire repo in a safe location.** It provides functionality to :
    * [Rebase Commits](#rebasing) (define a new parent Commit for an ordered sequence of Commits)
    * [Squash Commits](#squashing) (condense several Commits into one Commit)
    * [Delete Commits](#deleting)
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




# Rebasing
* Suppose you wish to incorporate the updates from Commit "B02" into the Branch "BranchC".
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




# Squashing
* Text




# Deleting
* Text