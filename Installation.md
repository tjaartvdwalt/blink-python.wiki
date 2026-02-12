# Installation on Windows

## Prerequisites

Install Python 3.11 from the official Python website <https://www.python.org/ftp/python/3.11.9/python-3.11.9-amd64.exe>

**Important Notes:**
- Mediapipe does not yet support newer versions of Python. Install Python 3.11 from the link above
- Do not install Python from the Windows App Store

When installing Python, it is important to select "add python.exe to PATH"

<img width="455" height="281" alt="screenshot-2026-02-07-212948" src="https://github.com/user-attachments/assets/f5a6d2df-833c-4d57-85bd-f21e19238938" />



## Installation

Download the latest wheel file from the repository releases <https://github.com/tjaartvdwalt/blink-python/releases/latest>
This will be the file named with the format: `blink-x.x.x-py2.py3-none-any.whl`

From the Windows Command Prompt (you can find it by typing cmd in the search), find where you have downloaded the file, and install it using the pip command.

**Note:**
pip is part of Python that you installed earlier, and if you checked "add python.exe to PATH", the command should succeed.

<img width="768" height="437" alt="screenshot-2026-02-11-212007" src="https://github.com/user-attachments/assets/95ccba9f-832f-4b7f-bda3-11e2ecedd63d" />


```bash
pip install  blink-0.0.2-py2.py3-none-any.whl
```

Once this is done, you should have the `blink` command available

# Upgrading

To Upgrade to a newer version, you can follow exactly the same process. The pip command will replace the old version of blink with the new version
