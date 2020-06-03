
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



## Getting Started

### Sequence diagram:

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
### C4 - Context Diagram
```
@startuml
!include <c4/C4_Context.puml>  

'ref http://plantuml.com/stdlib
!include <office/Users/user.puml>
!include <office/Users/mobile_user.puml>

LAYOUT_WITH_LEGEND()

title System Context diagram for Internet Banking System

Person(customer  , Customer , "<$user> <$mobile_user>\n A customer of the bank, with personal bank accounts" )

System(banking_system, "Internet Banking System", "Allows customers to view information about their bank accounts, and make payments.")

System_Ext(mail_system, "E-mail system", "The internal Microsoft Exchange e-mail system.")
System_Ext(mainframe, "Mainframe Banking System", "Stores all of the core banking information about customers, accounts, transactions, etc.")

Rel(customer, banking_system, "Uses")
Rel_Back(customer, mail_system, "Sends e-mails to")
Rel_Neighbor(banking_system, mail_system, "Sends e-mails", "SMTP")
Rel(banking_system, mainframe, "Uses")
@enduml
```

## Tips
- PDF Guide:  http://plantuml.com/guide
- Embed in Markdown: https://gist.github.com/noamtamim/f11982b28602bd7e604c233fbe9d910f

### Related
- https://crashedmind.github.io/PlantUMLHitchhikersGuide/
- https://github.com/RicardoNiepel/C4-PlantUML
- https://github.com/RicardoNiepel/Azure-PlantUML
- https://c4model.com/
- https://adrianvlupu.github.io/C4-Builder/#/?id=overview
- https://github.com/skleanthous/C4-PlantumlSkin