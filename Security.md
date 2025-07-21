# Security

## Secret Detection
- API keys (AWS, GCP, Azure, GitHub, Stripe, …)  
- Passwords, tokens, certificates  
- Personal data (emails, phone numbers, cards)

## Workspace Isolation
- Operations limited to project dir  
- Respects `.gitignore`  
- Binary files skipped

## Safe Confirmation
- Destructive tasks always preview & require `y/n`

## Resource Controls
`max_file_size` (default 512 KB) limits large reads; adjust in `.loom/config.json`.