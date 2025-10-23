**[Use uv to manage python package]**
* `https://dev.to/codemee/shi-yong-uv-guan-li-python-huan-jing-53hg`


**[Use UV to set default python version]**
* Set default python version to python 3.9
* `# uv python pin 3.9`

**[Check current UV default python version]**
* `# uv run python`
* `Python 3.9.23 (main, Jul 11 2025, 22:43:44)`
* `[Clang 20.1.4 ] on linux`
* `Type "help", "copyright", "credits" or "license" for more information.`

**[Use UV to create venv]**

`root@evchang:/home/evchang/local_qaf# uv venv`

`Using CPython 3.9.23`

`Creating virtual environment at: .venv`

`Activate with: source .venv/bin/activate`


**[Use UV to install library ]**
* 	1. Need to create venv first
* 	2. Run command:

`# uv pip install -r ./qaf/requirements.txt`

**[List the python library which create by uv venv]**

`# uv pip list`