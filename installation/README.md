---
description: Getting OF-Scraper onto your system
---

# Install

***

## Version Info

> ℹ️ **This fork is on PyPI as `ofscraper-community`.** The command is still `ofscraper`. `datawhores/OF-Scraper` also publishes this same code as `ofscraper` (versions `3.14.7` and older are upstream's old code without the fork's fixes).

> ℹ️ Check the [GitHub Releases page](https://github.com/cloakedkeys/OF-Scraper-Community/releases) for the latest release.

[![drawing](https://img.shields.io/github/v/release/cloakedkeys/OF-Scraper-Community?label=release&color=00a8e8)](https://github.com/cloakedkeys/OF-Scraper-Community/releases/latest)

***

## Before Starting

This guide assumes you have your terminal open and Python installed. If you need help with that first, see:

[Installing Prerequisites](pre-install-guide/)

***

## Install via a package manager

> ℹ️ **uv is recommended.** It installs each tool in its own isolated virtual environment, which:
>
> * **Prevents conflicts** with other Python packages or system-wide installs.
> * **Simplifies updates** when new releases come out.

### **Option 1: uv Install**

[UV Install](uv-install.md)

### **Option 2: pipx install**

```sh
pipx install ofscraper-community
```

Like `uv`, `pipx` gives the tool its own environment.

### **Option 3: PIP install**

```sh
pip install ofscraper-community
```

Use a virtual environment, as `pip` installs into the current Python environment.

To use [PostgreSQL](../page/postgresql.md) instead of a database file per creator, install the `postgres` extra:

```sh
pip install "ofscraper-community[postgres]"
```

The extra needs 3.18.0 or later. See the [PostgreSQL page](../page/postgresql.md#what-you-need).

> ℹ️ **Don't install `ofscraper` and `ofscraper-community` together with pip.** Both provide the `ofscraper` command, so they overwrite each other. Run `pip uninstall ofscraper` first. If you already have both, uninstall both and then install `ofscraper-community` again. `uv` and `pipx` keep each tool separate, so they don't have this problem.

To get the latest changes on `main` before they're released, install from GitHub:

```sh
pip install git+https://github.com/cloakedkeys/OF-Scraper-Community
```

## Updating

1. **Back up your config folder first:** `.config/ofscraper` in your home folder (see [Config Location](../getting-started/config-options/config-location.md)). It holds `config.json`, your auth and each profile's settings. To restore it, copy it back.
2. **Update the way you installed:**
   * uv: `uv tool upgrade ofscraper-community` (see [UV Install](uv-install.md#upgrade))
   * pipx: `pipx upgrade ofscraper-community`
   * pip: `pip install --upgrade ofscraper-community`, with the same Python you installed it with
3. **Check it:** run `ofscraper doctor`. Its `install` line shows the version and the Python that's running, and `ofscraper on PATH` warns when the `ofscraper` command starts a different install.

### When an update leaves it broken

Errors such as `No module named ...` or `cannot import name ...` after an update usually mean two installs are mixed up: often an old one in another Python version that the `ofscraper` command still starts. Don't copy files from GitHub into the install folder; reinstall instead:

1. Back up your config folder, as above.
2. Uninstall every copy you have:
   * pip: `pip uninstall ofscraper-community ofscraper` (repeat until pip says neither is installed)
   * uv: `uv tool uninstall ofscraper-community`
   * pipx: `pipx uninstall ofscraper-community`
3. If you have multiple Python versions, uninstall from each one. On Windows, `py --list` shows them, and `py -3.11 -m pip uninstall ofscraper-community ofscraper` uninstalls from Python 3.11.
4. If you used `pip`, check your Python `site-packages` folder and delete any leftover `ofscraper` folder.
5. Reinstall using one method from above.
6. Run `ofscraper doctor` and check the `install` and `ofscraper on PATH` lines. On Windows you can also run a specific Python's install directly: `py -3.13 -m ofscraper doctor`.

## Install via Docker

[Docker](docker.md)

## Compiled Binaries \[No Install]

> ℹ️ A PyInstaller binary bundles OF-Scraper, Python, and its dependencies into a single executable or folder, so you can run it without installing Python.

> ℹ️ Support for issues specific to PyInstaller may be limited.

[Binary Releases](binary-releases.md)
