# Wiki
## Diagrams with Mermaid
### Why Mermaid
* I recommend using Mermaid
* Mermaid is very good at some things
    1. Editing flowcharts is, in my opinion, easier than in GUI-based Apps because Mermaid has good default behavior for sorting the flowchart.
    2. It takes very little effort to make something "presentable" using Mermaid.
        * Most of the decorations available (fonts, shapes, sorting, myriad arrow options, etc.) have good defaults.
        * The syntax is easy to learn
    3. Mermaid is capable of complicated outputs.

### Useful Links
* Below is a link to Mermaid's official homepage
    *  [Mermaid's official homepage](https://mermaid.js.org/#/)
* Below is a link to a web-based live-editor one may employ as a Sandbox for Mermaid.
    * [Online Mermaid Sandbox](https://mermaid.live/edit#pako:eNpVj80KwkAMhF8l5KRgX6AHQVv1IijobddDaNPuIvvDdotI23d3ay-aU5j5JkwGrFzNmGMbyCu4l9JCmp0oVNBdNNQ9IMu244kjGGf5PcJ-dXLQKee9tu164fczBMVwnjGGqLR9TotVfPMXyyOU4kw-Ov_4de4vN8JB6KtK5_8dFTiljqKhvKGsogAFhS-CGzQcDOk6VR9mRWJUbFhintaawlOitFPiqI_u9rYV5jH0vMHe1xS51JQ-Nos4fQAxIlOw)

### Example
```mermaid
    flowchart TD
        A[Christmas] -->|Get money| B(Go shopping)
        B --> C{Let me think}
        C -->|One| D[Laptop]
        C -->|Two| E[iPhone]
        C -->|Three| F[fa:fa-car Car]
        D --> G[End]
        E --> G[End]
        F --> G[End]
```