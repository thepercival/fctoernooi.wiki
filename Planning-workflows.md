## decision graph
```mermaid
flowchart TD
    client --> fctoernooi-api
    fctoernooi-api --> planning-available{is planning available?}
    planning-available -->|yes| sendback
    planning-available -->|no| create-planning
```

## successful
```mermaid
sequenceDiagram
    client-->>fctoernooi-api: Give me planning X!
    fctoernooi-api-->>planning-scheduler-api: Give me planning X!
    planning-scheduler-api-->>fctoernooi-api: Here you are
    fctoernooi-api-->>client: Here you are
```



