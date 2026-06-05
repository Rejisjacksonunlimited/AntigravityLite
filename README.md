# AntigravityLite

A lightweight browser automation and profile management system designed for isolated workspace control and automated browser execution.

## Overview

AntigravityLite is a configuration-driven framework that manages:
- **Browser profiles** with customized Chrome/Chromium settings
- **Isolated workspaces** for project-specific work
- **Automated snapshots** with configurable retention
- **Browser execution flags** for headless and sandboxed execution
- **Autosave functionality** for workspace persistence

## Project Structure

```
AntigravityLite/
├── antigravity.json                 # Main configuration file
├── settings.json                    # Application settings
├── antigravity-browser-flags.txt   # Chrome/Chromium launch flags
├── browser-profile/                # Browser user profile directory
└── workspace/                      # Project root workspace
```

## Files Description

### `antigravity.json`
Main configuration file that specifies:
- **projectRoot**: Path to the workspace directory
- **browserProfile**: Path to the browser profile directory
- **maxSnapshots**: Maximum number of workspace snapshots to retain (default: 3)

```json
{
  "projectRoot": "C:\\AntigravityLite\\workspace",
  "browserProfile": "C:\\AntigravityLite\\browser-profile",
  "maxSnapshots": 3
}
```

### `settings.json`
Application-level settings:
- **autosaveIntervalMs**: Autosave frequency in milliseconds (default: 5000ms / 5s)

```json
{
  "autosaveIntervalMs": 5000
}
```

### `antigravity-browser-flags.txt`
Chrome/Chromium command-line flags for browser automation:
- `--single-process`: Run browser in single process mode
- `--disable-gpu`: Disable GPU acceleration
- `--disable-dev-shm-usage`: Disable /dev/shm usage (useful in Docker/sandboxed environments)
- `--disable-software-rasterizer`: Disable software rasterizer
- `--no-sandbox`: Disable sandboxing (security consideration for automation)
- `--disable-background-networking`: Disable background networking
- `--disable-default-apps`: Don't load default apps
- `--disable-extensions`: Disable all extensions

### `browser-profile/`
Browser user profile directory containing:
- Browser cache and session data
- User preferences and settings
- Extension data (if applicable)
- Cookies and storage data

### `workspace/`
Project root workspace directory for isolated work

## Use Cases

- **Automated testing**: Run tests in isolated browser environments
- **Web scraping**: Execute scraping tasks with dedicated profiles
- **Browser automation**: Control browser instances with specific configurations
- **Snapshot management**: Maintain multiple workspace states
- **Headless browsing**: Execute browser operations in headless mode

## Configuration

To customize AntigravityLite for your environment:

1. Edit `antigravity.json` to adjust paths and snapshot settings
2. Modify `settings.json` to change autosave intervals
3. Update `antigravity-browser-flags.txt` to add/remove Chrome flags
4. Place your project files in the `workspace/` directory

## Requirements

- Windows OS (current implementation)
- Chrome/Chromium browser
- Optional: Docker or virtualization for sandboxed execution

## License

MIT License - Feel free to use and modify for your needs.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.
