# Task System

Loom executes all code operations through concise, natural-language tasks.

## Core Task Types

| Task | Purpose | Example |
|------|---------|---------|
| **READ** | View file contents | `🔧 READ main.go (max:100)` |
| **EDIT** | Modify / create file | `🔧 EDIT main.go → add error handling` |
| **LIST** | List directory | `🔧 LIST . recursive` |
| **RUN**  | Execute shell cmd | `🔧 RUN go test` |

## Lifecycle
1. Plan (AI suggests)  
2. Preview (diff & rationale)  
3. Approve (`y/n`)  
4. Execute

## Formats
- Preferred: `🔧 EDIT file.go → description`
- Alternate (no emoji): `EDIT file.go`

## Special Modes
- Sequential exploration (auto deep-dive)  
- `/debug` to inspect task parsing