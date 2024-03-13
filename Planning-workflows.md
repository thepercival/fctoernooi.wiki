sequenceDiagram
    client-->>fctoernooi-api: Give me planning X!
    fctoernooi-api-->>planning-scheduler-api: Give me planning X!
    planning-scheduler-api-->>fctoernooi-api: Here you are
    fctoernooi-api-->>client: Here you are