The following guide describes how to set up a development environment for SfM Flow using [Visual Studio Code](https://code.visualstudio.com/).

## Requirements

- [Blender 2.80.75](https://www.blender.org/download/releases/) or later ([Blender 2.93 LTS](https://www.blender.org/download/lts/2-93/) recommended) &nbsp;—&nbsp; tested on Ubuntu 18.04 and Windows 10
- [Visual Studio Code](https://code.visualstudio.com/Download)
- python-pip
- python-virtualenv

## Setup for development

Please note that some configurations are machine-dependent. For example, some paths must be adjusted based on your system configuration.

1. Repository clone & environment setup:

    - __Linux__

        ```bash
        git clone https://github.com/davidemarelli/sfm_flow.git
        cd sfm_flow
        virtualenv -p <path to blender>/<blender version>/python/bin/python3.7m ./.venv
        source .venv/bin/activate
        pip install -r requirements.txt
        ```

        _create a `.env` file inside the project root and set `PYTHONPATH=<path to blender>/<blender version>/scripts/modules:${PYTHONPATH}`_
        >NOTE: &nbsp; avoid usage of tilde expansion expressions.

        _Additional linux notes:_

        >Code formatting: &nbsp; Blender for Linux does not include `lib2to3` that is required by `autopep8`, if you plan to use auto-formatting features copy the `lib2to3` folder of a working python 3.7 installation in `<path to blender>/<blender version>/python/lib/python3.7/`.

    - __Windows__

        ```powershell
        git clone https://github.com/davidemarelli/sfm_flow.git
        cd sfm_flow
        virtualenv -p "<path to blender>\<blender version>\python\bin\python.exe" .\.venv
        .venv\Scripts\activate
        pip install -r requirements.txt
        ```

        _create a `.env` file inside the project root and set `PYTHONPATH=<path to blender>\\<blender version>\\scripts\\modules;${PYTHONPATH}`_

2. Run & debug:

    - Start VS Code, open the project folder from menu _File -> Open Folder_.
    - Install the suggested extensions (full list in [extensions.json](../blob/master/.vscode/extensions.json)). Only [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and [Blender Development](https://marketplace.visualstudio.com/items?itemName=JacquesLucke.blender-development) are required.
    - In `.vscode/settings.json` adjust _`python.pythonPath`_ for your configuration.
    - _Ctrl+Shift+P -> Blender: Start_. The first time will ask to locate the Blender's executable.

3. Distribute:

    Is it possible to pack the add-on in a zip file installable directly from Blender.

    - Run the VSCode task `Build zip`.
    - Find the zip file in a `build` folder inside the project root.
    - Start Blender and navigate to `Edit -> Preferences -> Add-ons`; click on `Install...` and select the add-on's zip.