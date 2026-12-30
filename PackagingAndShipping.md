1.Save your environment with printenv to a file, create a venv, activate it, printenv to another file and diff before.txt after.txt. What changed in the environment? Why does the shell prefer the venv? Run which deactivate and reason about what the deactivate bash function is doing. <br>
<img width="933" height="433" alt="image" src="https://github.com/user-attachments/assets/05683d7a-42f1-462f-bf24-2223a2c65fbf" /> 
The main difference is that after.txt added VIRTUAL_ENV, VIRTUAL_ENV_PROMPT and PS1, and prepended .venv/bin to PATH. The shell prefers venv as it puts the bin directory first in the shell's PATH, causing it to be called first and appearing to be favored. The deactivate function exits the environment and restores the previous path. However which deactivate searches for a shell function named deactivate, which in this case returns nothing. <br>
<img width="934" height="110" alt="image" src="https://github.com/user-attachments/assets/5fb35656-6f68-4930-b306-c5e45c03bc8b" /> <br>
2. Create a Python package with a pyproject.toml and install it in a virtual environment. Create a lockfile and inspect it. <br>


