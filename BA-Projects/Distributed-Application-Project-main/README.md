[Software projects](../) / Java / Android

# Distributed activity tracker

Split GPS activity processing across a coordinator and workers, then combine the results for an Android client.

## Trace a GPX activity

```mermaid
flowchart LR
    A[Android client] -->|GPX activity| B[Master]
    B -->|Work units| C[Workers]
    C -->|Partial results| B
    B -->|Activity summary| A
```

| Component | Where to start | Responsibility |
| --- | --- | --- |
| Client | [MainActivity](Android/java/client/MainActivity.java) | User interaction and client workflow |
| Master | [Coordinator](Master/master/nodes/Master.java) and [aggregation](Master/computations/Computer.java) | Coordinate tasks and combine partial results |
| Worker | [Worker process](Worker/worker/nodes/Worker.java) and [calculations](Worker/computations/Computer.java) | Compute activity metrics from waypoints |

The repository contains source trees for the three components. Rebuilding the Android client requires a separate Android project configuration.
