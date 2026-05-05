# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

phpSysInfo is a PHP application that displays system information (CPU, memory, disks, network, sensors, etc.) in a web interface. It parses `/proc`, system commands, and WMI (on Windows) to gather data, generates XML, and renders it via multiple frontend modes.

## Running locally

Requires PHP 5.1.3+ with extensions: SimpleXML, PCRE, XML, DOM. Optional: mbstring, com_dotnet (Windows), xsl (static mode), json (bootstrap mode).

```bash
# Quick start with PHP built-in server
cp phpsysinfo.ini.new phpsysinfo.ini
php -S localhost:8080

# Docker
docker build -t phpsysinfo .
docker run -i -p 8080:80 -t phpsysinfo
```

No build system, no package manager dependencies, no test suite.

## Configuration

All config lives in `phpsysinfo.ini` (INI format, parsed by `read_config.php` into PHP constants with `PSI_` prefix). Copy `phpsysinfo.ini.new` as starting point. Config sections map to constants:
- `[main]` → `PSI_*` (e.g., `DEBUG=true` → `PSI_DEBUG`)
- `[sensor_*]` → `PSI_SENSOR_*_*`
- `[pluginname]` → `PSI_PLUGIN_PLUGINNAME_*`

## Architecture

### Request flow

1. `index.php` — entry point, routes to display mode (static/dynamic/bootstrap/auto/xml/json) based on `?disp=` param or `DEFAULT_DISPLAY_MODE` config
2. `xml.php` — API endpoint, returns system data as XML or JSON. Accepts `?plugin=` for individual plugin data, `?json` for JSON output
3. `js.php` — serves compressed JavaScript

### Core layers

- **OS classes** (`includes/os/class.{OSName}.inc.php`) — each implements `PSI_Interface_OS` (methods: `build()`, `getSys()`, `getEncoding()`, `getLanguage()`). Abstract base is `class.OS.inc.php`. The correct OS class is instantiated based on `PHP_OS` or `PSI_OS` config override.
- **XML generation** (`includes/xml/class.XML.inc.php`) — collects data from OS class into SimpleXML structure
- **Output layer** (`includes/output/`) — `WebpageXML` (raw XML/JSON), `WebpageXSLT` (static XSLT), `Webpage` (dynamic/bootstrap HTML)
- **Transfer objects** (`includes/to/`) — `System`, `MBInfo`, `UPSInfo`, and device classes (CPU, Disk, Net, Sensor, HW, UPS)
- **CommonFunctions** (`includes/class.CommonFunctions.inc.php`) — static utility class: `executeProgram()`, `rfts()` (read file to string), file/command wrappers with logging support

### Sensor/monitoring backends

`includes/mb/` — motherboard/hardware monitoring classes (lmsensors, hwmon, ipmitool, nvidia-smi, etc.)
`includes/ups/` — UPS monitoring classes (apcupsd, nut, pmset, snmpups)

### Plugin system

Plugins live in `plugins/{name}/` with required structure:
```
plugins/{name}/
  class.{name}.inc.php   — extends PSI_Plugin, implements execute() and xml()
  js/{name}.js           — frontend rendering
  lang/en.xml            — translations (minimum)
  css/{name}.css         — optional styles
```

Enabled via `PLUGINS="name1,name2"` in phpsysinfo.ini. Plugin config goes in `[name]` INI section.

### Frontend modes

- **dynamic** — jQuery-based, AJAX polls `xml.php`, JS renders HTML (`js/phpsysinfo_dynamic.js`)
- **bootstrap** — Twitter Bootstrap template, similar AJAX approach (`js/phpsysinfo_bootstrap.js`)
- **static** — server-side XSLT transform (`templates/index_static.xslt`)

### Autoloading

`includes/autoloader.inc.php` — custom `spl_autoload_register` that searches specific directories by convention. Class files are named `class.{ClassName}.inc.php`.

### Data access pattern

OS classes and plugins use two access modes configured per feature:
- `ACCESS="command"` — execute system commands via `CommonFunctions::executeProgram()`
- `ACCESS="data"` — read from pre-generated files in `data/` directory (for restricted environments)

## Adding a new OS

1. Create `includes/os/class.{OSName}.inc.php` extending `OS` and implementing `PSI_Interface_OS`
2. The class is auto-selected when `PHP_OS` matches or `PSI_OS` is set in config

## Key conventions

- Version: 3.4.x (defined in `read_config.php`)
- License: GPL-2.0-or-later
- 41 language translations in `language/*.xml`
- Sample data for testing in `sample/` directory (organized by OS/feature)
- XSD schema: `phpsysinfo3.xsd`
