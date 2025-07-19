# Commands

## 🔄 Backup Commands
| Command | Parameters | Description |
|---------|------------|-------------|
| **`backup create`** | `[--backupName]` (optional)<br>`[--serverName]` (optional) | Creates a server backup:<br>- Prompts for backup name (auto-generates if omitted)<br>- Interactive server selection if not provided<br>- Shows progress bar during compression |
| **`backup restore`** | `[--backupName]` (optional)<br>`[--serverName]` (optional) | Restores a backup:<br>- Interactive selection for missing parameters<br>- ⚠️ **Overwrites target server files**<br>- Requires confirmation |
| **`backup delete`** | `--backupName` (optional) | Deletes a backup:<br>- Shows interactive selector if name not provided<br>- Requires confirmation |
| **`backup list`** | *(No parameters)* | Lists all available backups in `.zip` format |

## ⚙️ Configuration Commands
| Command | Parameters | Description |
|---------|------------|-------------|
| **`config set`** | `[--key]` (optional)<br>`[--value]` (optional) | Sets configuration property:<br>- Interactive key selector if omitted<br>- Prompts for value if not provided<br>- Shows before/after values |
| **`config get`** | `[--key]` (optional) | Gets configuration value:<br>- Lists available keys interactively if omitted |
| **`config list`**,<br>`config ls` | *(No parameters)* | Lists all configuration properties |
| **`config reset`** | *(No parameters)* | Resets all configurations to default values |

## 🖥️ Server Commands
| Command | Aliases | Parameters | Description |
|---------|---------|------------|-------------|
| **`server create`** | `sc` | `[--serverName]` (opt)<br>`[--loaderType]` (opt)<br>`[--loaderVersion]` (opt)<br>`[--minecraftVersion]` (opt) | Creates new server:<br>- Prompts for missing values<br>- Supports Vanilla/Forge/NeoForge loaders<br>- Auto-detects available versions |
| **`server list`** | `sl` | *(No parameters)* | Lists all available servers |
| **`server delete`** | `sd` | `[--serverName]` (optional) | Deletes a server:<br>- Interactive selection<br>- Requires confirmation<br>- ⚠️ Irreversible operation |
| **`server start`** | `ss` | `[--serverName]` (optional) | Starts a server:<br>- Auto-detects server type<br>- Handles OS-specific launch arguments<br>- Supports Forge/NeoForge/Vanilla |

## 🔌 Loader Commands
| Command | Aliases | Parameters | Description |
|---------|---------|------------|-------------|
| **`loader list`** | `loader ls` | *(No parameters)* | Lists available server loaders (Vanilla, Forge, NeoForge) |

## 🔄 Update Commands
| Command | Parameters | Description |
|---------|------------|-------------|
| **`update check`** | *(No parameters)* | Checks for application updates |

## 🛠️ Built-In Commands
| Command | Parameters | Description |
|---------|------------|-------------|
| **`help`** | *(No parameters)* | Shows command help |
| **`stacktrace`** | *(No parameters)* | Displays last error stacktrace |
| **`clear`** | *(No parameters)* | Clears terminal screen |
| **`version`** | *(No parameters)* | Displays application version |
| **`exit`**,**`quit`** | *(No parameters)* | Terminates the application |

# Usage Notes

## Parameter Conventions
- **`[parameter]`**: Optional parameter
- **`--flag=value`**: Syntax for parameter input
- **Interactive prompts** activate when optional parameters are omitted