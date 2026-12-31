1.Save your environment with printenv to a file, create a venv, activate it, printenv to another file and diff before.txt after.txt. What changed in the environment? Why does the shell prefer the venv? Run which deactivate and reason about what the deactivate bash function is doing. <br>
<img width="933" height="433" alt="image" src="https://github.com/user-attachments/assets/05683d7a-42f1-462f-bf24-2223a2c65fbf" /> <br>
The main difference is that after.txt added VIRTUAL_ENV, VIRTUAL_ENV_PROMPT and PS1, and prepended .venv/bin to PATH. The shell prefers venv as it puts the bin directory first in the shell's PATH, causing it to be called first and appearing to be favored. The deactivate function exits the environment and restores the previous path. However which deactivate searches for a shell function named deactivate, which in this case returns nothing. <br>
<img width="934" height="110" alt="image" src="https://github.com/user-attachments/assets/5fb35656-6f68-4930-b306-c5e45c03bc8b" /> <br>
2. Create a Python package with a pyproject.toml and install it in a virtual environment. Create a lockfile and inspect it. <br>
<img width="1870" height="503" alt="image" src="https://github.com/user-attachments/assets/0e44665e-92f6-44bb-925e-546f095f0c69" /> <br>
<img width="937" height="471" alt="image" src="https://github.com/user-attachments/assets/b525f695-0778-40a6-b087-ed8615dbaea8" /> <br>
Python package being installed in a new virtual environment
<img width="421" height="312" alt="image" src="https://github.com/user-attachments/assets/d7e6c813-a724-4565-97ab-74dcb20b4c18" /> <br>
Dependency tree after creating lockfile <br>
3. Install Docker and use it to build the Missing Semester class website locally using docker compose <br>
<img width="1703" height="1042" alt="image" src="https://github.com/user-attachments/assets/6b4f49ea-7e9f-4406-8ef9-c72851468e7c" /> <br>
4. Write a Dockerfile for a simple Python application. Then write a docker-compose.yml that runs your application alongside a Redis cache. <br>
<img width="1868" height="549" alt="image" src="https://github.com/user-attachments/assets/a19c139f-12b2-4e95-a2a1-191a769e840a" /> <br>
<img width="1235" height="73" alt="image" src="https://github.com/user-attachments/assets/45155770-29dd-418e-bbda-c2ae6025397d" /> <br>
The app used in question can be viewed here: https://github.com/taiyoson2742/pythonTimer <br>
5. Publish a Python package to TestPyPI. Then build a Docker image with said package and push it to ghcr.io. <br>
If cowsay is considered a real and serious program, then I think mine is serious enough. https://pypi.org/project/interjection/ <br>
docker image being pushed to github actions <img width="1146" height="406" alt="image" src="https://github.com/user-attachments/assets/7ca3e98c-8c9c-4df2-bbca-eb4b9e8a5934" /> <br>
<img width="1150" height="326" alt="image" src="https://github.com/user-attachments/assets/3c25dde6-f15d-4957-96b6-c8900ab825a7" /> <br>
6. Make a website using GitHub Pages <br>
https://taiyoson2742.github.io/ <br> I do not feel like paying for another domain












