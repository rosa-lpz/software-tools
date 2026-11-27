# [Flowcharts](https://mermaid.ai/open-source/syntax/flowchart.html)

## Examples

* [Database](database.md)
* [Classification of SQL](classification-sql.md)
* [Classification of Mathematics](classification-math.md)



## Direction

###  From top to bottom (TD)

This statement declares the direction of the Flowchart.

This declares the flowchart is oriented from top to bottom (`TD` or `TB`).



### From left to right (LR)

This declares the flowchart is oriented from left to right (`LR`).

```bash
---
config:
  htmlLabels: false
---
flowchart LR
    conceptual["Conceptual"]
    logical["Logical"]
    physical["Physical"]
    conceptual --> logical-->physical
```



```mermaid
---
config:
  htmlLabels: false
---
flowchart LR
    conceptual["Conceptual"]
    logical["Logical"]
    physical["Physical"]
    conceptual --> logical-->physical
```





# References

* [Mermaid - Flowcharts](https://mermaid.ai/open-source/syntax/flowchart.html)
