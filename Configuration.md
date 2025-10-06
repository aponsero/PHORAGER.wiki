# Phorager Configuration

The `phorager config` command manages your personal Phorager settings. This is typically the first command you'll run to set up your preferred installation backend and locations.

## Overview

Phorager uses a two-step workflow for the installation:
1. **Configure** - Set your preferences (backend, locations)
2. **Install** - Install tools and databases

## Configuration Commands

### Set Configuration
Set your preferred installation backend and locations:

```bash
phorager config set [OPTIONS]
```

**Options:**
- `--backend [conda|singularity]` - Choose installation method
- `--db-location PATH` - Directory for database installations
- `--cache-location PATH` - Directory for conda packages or singularity containers

**Examples:**
```bash
# Set backend to conda
phorager config set --backend conda

# Set database location
phorager config set --db-location /data/phorager/databases

# Set cache location
phorager config set --cache-location /data/phorager/cache

# Set multiple options at once
phorager config set --backend conda --db-location /data/phorager/databases --cache-location /data/phorager/cache
```

### Show Configuration
Display your current configuration:

```bash
phorager config show [--json]
```

**Options:**
- `--json` - Output in JSON format

**Examples:**
```bash
# Show human-readable configuration
phorager config show

# Show configuration in JSON format
phorager config show --json
```

**Example Output:**
```
Phorager Configuration:
========================
Backend             : conda
Db Location         : /data/phorager/databases
Cache Location      : /data/phorager/cache

Config file: /home/user/.phorager/config.json
```

### Reset Configuration
Reset all settings to defaults:

```bash
phorager config reset [--confirm]
```

**Options:**
- `--confirm` - Skip confirmation prompt

**Examples:**
```bash
# Reset with confirmation prompt
phorager config reset

# Reset without prompt
phorager config reset --confirm
```

## Configuration Details

### Backend Options

**Singularity (default):**
- Uses pre-built containers
- Good for HPC environments
- No dependency conflicts
- Requires singularity installation

**Conda:**
- Uses conda environments
- Faster installation
- Good for local machines
- Requires conda

### Default Behavior

If you don't set configuration, Phorager will:
- Use singularity backend
- Use default locations from pipeline configuration

### Configuration File

Your settings are saved to `~/.phorager/config.json`. This file is automatically created when you first set any configuration.

## Common Workflows

### First-time Setup
```bash
# Check what the defaults are
phorager config show

# Set your preferences
phorager config set --backend conda --db-location /data/phorager

# Verify settings
phorager config show
```

### Switching Backends
```bash
# Switch to conda
phorager config set --backend conda

# Switch to singularity
phorager config set --backend singularity
```

### Custom Locations for Different Projects
```bash
# Project A setup
phorager config set --db-location /projects/projectA/phorager

# Project B setup  
phorager config set --db-location /projects/projectB/phorager
```

### Reset Everything
```bash
# Start fresh
phorager config reset --confirm
phorager config show
```

## Tips

1. **Set configuration before installing** - This ensures your preferences are used
2. **Use absolute paths** - Relative paths are resolved to absolute paths automatically
3. **Paths are created automatically** - Don't worry if directories don't exist yet
4. **Configuration persists** - Set once, use many times
5. **Easy to change** - Reconfigure anytime with `config set`

## Troubleshooting

**Config file issues:**
- Delete `~/.phorager/config.json` and start fresh
- Use `phorager config reset --confirm`

**Backend not working:**
- Check that conda/singularity is installed
- Try the other backend option