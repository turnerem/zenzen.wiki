## Quick Start

```bash
# 1. Setup database and config
cp config.example.yaml config.yaml
# Edit config.yaml with your PostgreSQL connection

# 2. Create test data
go run . setup

# 3. Launch TUI
go run .
```

**TUI Controls:**
- `↑/↓` - Navigate entries
- `Enter` - View/edit entry
- `Tab` - Switch fields (tags, estimated, body)
- `Ctrl+S` - Save
- `Ctrl+D` - Delete
- `Ctrl+C` - Exit

**TUI Logging:**
Logs are written to `zenzen.log` to keep the display clean. View logs with:
```bash
tail -f zenzen.log
```

See [QUICK_START.md](QUICK_START.md) for detailed setup instructions.