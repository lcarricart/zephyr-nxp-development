# NXP Zephyr development

## Current local layout

```text
zephyr-nxp-development/
├── .venv/                       Python virtual environment
├── .west/config                 west workspace configuration
├── .vscode/settings.json        VS Code settings
├── zephyr/                      Zephyr repository and west manifest
├── modules/hal/
│   ├── cmsis/
│   ├── cmsis_6/
│   └── nxp/
├── apps/
│   ├── README.md
│   ├── mcp_simple/                MCP configuration and client test
│   └── hello_world/
│       ├── CMakeLists.txt
│       ├── prj.conf
│       └── src/main.c
└── builds/hello_world/          generated build files
```

`zephyr/` tracks the `nxp/main` branch of [nxp-upstream/zephyr](https://github.com/nxp-upstream/zephyr) in the local `nxp-main` branch. Its `origin` remote points to the main Zephyr project and its `nxp` remote points to the NXP fork. The checkout and module directories are separate Git repositories. The workspace
root and `apps/` are ordinary directories. west uses `zephyr/west.yml` as its manifest. The board target is `frdm_mcxn947/mcxn947/cpu0`.

## Set up a new Windows computer

The project-owned [west.yml](west.yml) pins the NXP Zephyr commit and imports its module manifest. A fresh west workspace puts this repository beside the `zephyr` and `modules` directories. The steps below assume this repository and its manifest have been published first.

1. Install Python 3.12, Git, CMake, Ninja, gperf, devicetree compiler, and Zephyr SDK 1.0.1 (with the ARM toolchain), following the [Zephyr setup instructions](https://docs.zephyrproject.org/latest/develop/getting_started/index.html). Install NXP LinkServer to flash the FRDM-MCXN947.
2. In PowerShell, create a workspace and clone this repository:

   ```powershell
   mkdir zephyr-workspace
   cd zephyr-workspace
   git clone https://github.com/lcarricart/zephyr-nxp-development.git
   cd zephyr-nxp-development
   py -3.12 -m venv .venv
   . .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   python -m west init -l .
   python -m west update
   python -m pip install @((python -m west packages pip) -split ' ')
   ```

3. Set the SDK path for your machine and connect the board's J17 USB port:

   ```powershell
   $env:ZEPHYR_SDK_INSTALL_DIR = 'C:/path/to/zephyr-sdk-1.0.1'
   ```

Run the build commands below from the project repository. For the MCP example, follow [apps/mcp_simple/README.md](apps/mcp_simple/README.md).

Your existing `C:/zephyr-nxp-development` workspace still uses `zephyr/west.yml` directly, with `zephyr` and `modules` inside the repository directory. It has not been migrated to the fresh-clone layout above. Both manifests select the same Zephyr commit and module revisions for the verified MCP build.