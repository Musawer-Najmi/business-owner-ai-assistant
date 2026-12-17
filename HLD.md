# High-level design: AI assistant for a business owner

A generic design for a tool-using agent that works across business systems from a chat.

## Generic pattern

```mermaid
flowchart LR
  A["Request in chat"] --> B["AI agent picks tools"]
  B --> C{"Changes something?"}
  C -->|"No"| D["Answer"]
  C -->|"Yes"| E["Confirm with the person"]
  E --> F["Act"] --> D
```

## System context

```mermaid
flowchart LR
  Owner["Owner or staff"] <--> TG["Telegram"]
  TG <--> Router["Command router"]
  Router --> Agent["AI agent (Claude)"]
  Agent <--> Shop["Shopify"]
  Agent <--> ERP["Odoo"]
  Agent --> Flows["Other workflows"]
  Agent --> Sender["Approved message sender"]
  Sender --> WA["WhatsApp Business API"]
```

## Agent tools

| Tool | Access |
| --- | --- |
| Store queries | Read only |
| Order editing | Restricted |
| ERP operations | Actions on request |
| Production card request | Calls the production workflow |
| Order status list | Calls the report workflow |
| Customer message sender | Calls a guarded sending workflow |

## Flow 1: the agent

```mermaid
flowchart TD
  A["Request from the router"] --> B{"Authorised?"}
  B -->|"No"| C["Stop"]
  B -->|"Yes"| D["Agent reads message and memory"]
  D --> E{"Next step"}
  E -->|"Detail missing"| F["Ask for it"]
  E -->|"Needs confirmation"| G["Wait for the next message"]
  E -->|"Clear"| H["Use tools"]
  F --> I["Reply in chat"]
  G --> I
  H --> I
```

## Flow 2: guarded customer message

```mermaid
flowchart TD
  A["Approved message from the agent"] --> B["Clean recipient and text, read chat log"]
  B --> C{"Valid, allowed, existing chat, window open?"}
  C -->|"No"| D["Return the reason"]
  C -->|"Yes"| E["Send on WhatsApp"]
  E --> F["Log as sent or failed"]
  F --> G["Return the result"]
```

## Design decisions

- **Human approval:** the agent asks before most changes and before customer messages. For some tasks the direct instruction is the approval.
- **Guardrails outside the AI:** the message sender checks its own rules, whatever the agent asked for.
- **Failure handling:** a fallback reply is sent if the agent returns nothing.
- **State:** conversation memory and chat log.
