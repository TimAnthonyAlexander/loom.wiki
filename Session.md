# Session Management

## Persistence
- Autosave every 30 s (default)  
- Crash recovery on restart

## CLI
```bash
./loom --continue          # resume latest
./loom --session "id"      # load specific
./loom sessions list       # list all
./loom sessions clean      # purge old
```

## Audit Trail
Full task and diff log per session (`/tasks`).

## Recovery
```bash
./loom sessions recover    # attempt recovery
```