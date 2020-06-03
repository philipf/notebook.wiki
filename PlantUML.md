
## Installation

1. Install with Docker
   ```bash
   docker run -d -p 8080:8080 plantuml/plantuml-server:jetty
   ```

2. Install VS Code Extension

    https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml

    Change the following user settings in `settings.json`
    ```json
    "plantuml.server": "http://localhost:8080",
    "plantuml.render": "PlantUMLServer",
    "plantuml.diagramsRoot": "docs/diagrams/src",
    "plantuml.exportOutDir": "docs/diagrams/out",
    ```

   At the time of writing this document, WSL wasn't completely supported:
   https://github.com/qjebbs/vscode-plantuml/issues/304



## Get Started

Sample input:

```
@startuml
actor client
client -> APIM : api-call
APIM -> GoodTimes : /GetTime
APIM ->> Logging : /api/logging/audit
Logging -> Logging : Authenticate token
Logging -> FakeLoggingFunc
FakeLoggingFunc -> "Table Storage"
@enduml
```

### Tips
- PDF Guide:  http://plantuml.com/guide
- Embed in Markdown: https://gist.github.com/noamtamim/f11982b28602bd7e604c233fbe9d910f

#### Related
- https://crashedmind.github.io/PlantUMLHitchhikersGuide/
- https://github.com/RicardoNiepel/C4-PlantUML
- https://github.com/RicardoNiepel/Azure-PlantUML
- https://c4model.com/
- https://adrianvlupu.github.io/C4-Builder/#/?id=overview
- https://github.com/skleanthous/C4-PlantumlSkin