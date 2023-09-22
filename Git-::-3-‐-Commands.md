# paragraph
* Text
    * Text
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
* Text
    * Text
    ```mermaid
    flowchart LR
        M01 --> |BranchA| A01
        A01 --> |BranchA| A02
        A02 --> |BranchA| A03

        M01 --> |Main| M02
        M02 --> |Main| M03

        B02 --> C01_
        C01_ --> C02_
        C02_ --> C03_

        M01 --> |BranchB| B01
        B01 --> |BranchB| B02
        B02 --> |BranchB| B03
        B03 --> |BranchB| B04
        B04 --> |BranchB| B05

        B01 --> |BranchC| C01
        C01 --> |BranchC| C02
        C02 --> |BranchC| C03
    ```