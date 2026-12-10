# NemesIIS and iis2bleed investigation flows

High-level flows for the two IIS playbooks (as of 10 Dec 2026). Azure DevOps wiki syntax: paste each block as is.

## NemesIIS (CVE-2026-142748)

::: mermaid
graph TD
    A["Start: IIS host in scope?"] --> B["Step 0: Inventory<br/>w3wp.exe hosts, .NET build, patch + reboot state"]
    B --> C{"ASP.NET on affected .NET Framework?"}
    C -- No --> Z1["Out of scope<br/>Record and close"]
    C -- Yes --> D["Step 1: IIS log hunt from 1 Dec<br/>long paths, /.../, cookieless tokens, encoded quotes"]
    D --> E["Step 2: Endpoint hunt<br/>w3wp.exe child processes, excluding csc/vbc"]
    E --> F["Step 3: Correlate<br/>request to child process within 60s,<br/>file writes, outbound connections"]
    F --> G["Step 4: Host checks<br/>Temporary ASP.NET Files, web roots, live state"]
    G --> H{"Execution confirmed?"}
    H -- Yes --> I["Isolate host<br/>Image memory, preserve evidence"]
    I --> J["Scope app pool identity<br/>files, DBs, shares it could reach"]
    J --> K["Patch .NET + Windows CU<br/>then restart"]
    K --> L["Remove web shells, redeploy clean build"]
    L --> M["Rotate secrets + machine keys<br/>all farm nodes in one window"]
    M --> N["Report: NCSC / Microsoft<br/>Hunt 30 days"]
    H -- No --> O["Patch .NET + Windows CU<br/>then restart, confirm build"]
    O --> P{"Patch delayed?"}
    P -- Yes --> Q["WAF rules or block patterns<br/>Remove unused ASP.NET role"]
    P -- No --> R["Keep Step 1 + 2.1 as<br/>scheduled rules for 30 days"]
    Q --> R
    R --> S["Isolate / retire Server 2012 hosts"]
:::

## iis2bleed (CVE-2026-145705)

::: mermaid
graph TD
    A["Start: HTTP.sys host in scope?"] --> B["Step 0: Exposure inventory<br/>Windows CU + reboot, HTTP/2 or 3, 8.3 names, explicit machineKey"]
    B --> C{"Priority"}
    C -- "P1: exposed, unpatched, machineKey" --> D["Step 1: IIS log hunt from 8 Dec"]
    C -- "P2: exposed, no machineKey" --> D
    C -- "P3: internal or HTTP/2+3 off" --> X["Patch + light hunt"]
    D --> D1["Short-name config requests<br/>e.g. WEB~1.CON"]
    D1 --> D2["Same client then gets 206 bursts?"]
    D2 --> D3["Bugcheck 0x3B crashes since 8 Dec"]
    D3 --> E["Step 2: Follow-on abuse"]
    E --> E1["w3wp.exe child processes<br/>forged ViewState"]
    E --> E2["ASP.NET 1316 ViewState failures"]
    E --> E3["DB logins with app accounts<br/>from non-web hosts"]
    E1 --> F["Step 3: Host checks<br/>raw logs, crash dumps, record exposed secrets"]
    E2 --> F
    E3 --> F
    F --> G{"Leak or abuse evidence?"}
    G -- Yes --> H["Isolate, preserve logs + dumps"]
    H --> I["Patch Windows CU + .NET, restart"]
    I --> J["Rotate machineKey on all nodes<br/>and everywhere it is reused"]
    J --> K["Rotate connection strings + API keys<br/>review DB activity"]
    K --> L["Run NemesIIS Steps 2-4<br/>for code execution"]
    G -- No --> M["Patch Windows CU, restart, confirm build"]
    M --> N{"P1 host?"}
    N -- Yes --> O["Rotate machineKey + connection strings anyway"]
    N -- No --> P{"Patch delayed?"}
    O --> P
    P -- Yes --> Q["Disable HTTP/2 + 3<br/>Disable 8.3 short names"]
    P -- No --> R["Move machineKey out of web.config<br/>Log Range header + protocol<br/>Scheduled rules 30 days"]
    Q --> R
    X --> R
:::

## Containment (both CVEs, high level)

::: mermaid
graph TD
    A["Suspected NemesIIS or iis2bleed activity"] --> B{"Code execution seen?<br/>w3wp.exe children, web shell"}
    B -- Yes --> C["Isolate host<br/>MDE isolation or pull from load balancer"]
    C --> D["Preserve evidence<br/>memory image, IIS logs, event logs,<br/>Temp ASP.NET Files, crash dumps"]
    B -- No --> E{"Leak evidence?<br/>short-name 404 then 206 bursts"}
    E -- Yes --> D
    E -- No --> F["Patch now<br/>.NET update + Windows CU, restart"]
    D --> G["Patch<br/>.NET update + Windows CU, restart"]
    G --> H["Eradicate<br/>remove web shells, redeploy clean build"]
    H --> I["Rotate secrets<br/>machineKey on all farm nodes,<br/>connection strings, API keys, app pool account"]
    I --> J["Scope blast radius<br/>what the app pool identity and leaked accounts reached"]
    J --> K["Return to service<br/>confirm build, monitor"]
    F --> L{"Patch delayed?"}
    L -- Yes --> M["Interim controls<br/>WAF rules, disable HTTP/2 + 3,<br/>disable 8.3 names, remove unused ASP.NET"]
    L -- No --> N["Confirm build + last boot time"]
    M --> N
    K --> O["Report: NCSC / Microsoft<br/>Scheduled hunts for 30 days"]
    N --> O
:::
