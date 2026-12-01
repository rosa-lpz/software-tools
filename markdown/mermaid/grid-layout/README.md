# Grid Layout

## Example 1

```bash
---
config:
  layout: grid
---
flowchart TB
  A@{ row: 1, column: 1 } --> B@{ row: 1, column: 2 }
  B --> C@{ row: 2, column: 2 }
```



```mermaid
---
config:
  layout: grid
---
flowchart TB
  A@{ row: 1, column: 1 } --> B@{ row: 1, column: 2 }
  B --> C@{ row: 2, column: 2 }
```





## Example 2



```mermaid
---
config:
  layout: grid
---
agentflow-beta
  request["Receive request"]@{ shape: input, row: 1, column: 1 }
  plan["Plan work"]@{ shape: task, row: 1, column: 2  }
  run["Run tool"]@{ shape: tool, row: 1, column: 3  }
  publish["Publish result"]@{ shape: action, row: 1, column: 4  }

  request --> plan --> run --> publish
```



```bash
---
config:
  layout: grid
  grid:
    columnGap: 300
    placements:
      Draft: { row: 1, column: 1 }
      Review: { row: 1, column: 2 }
      Published: { row: 2, column: 2 }
---
stateDiagram-v2

  Draft --> Review
  Review --> Published
  Review --> Draft : changes requested

```





```mermaid
---
config:
  layout: grid
  grid:
    columnGap: 300
    placements:
      Draft: { row: 1, column: 1 }
      Review: { row: 1, column: 2 }
      Published: { row: 2, column: 2 }
---
stateDiagram-v2

  Draft --> Review
  Review --> Published
  Review --> Draft : changes requested

```

