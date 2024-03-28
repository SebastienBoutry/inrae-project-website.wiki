```mermaid
sequenceDiagram
    participant working directory
    participant stagging area
    participant local repo
    participant remote repo
    autonumber
    break config
    note right of working directory: git clone <url remote repo (https)>
    end
    remote repo->>working directory: git pull
    working directory->>stagging area: git add .
    stagging area->>local repo: git commit -m "message"
    local repo->>remote repo: git push origin main
```