Arguments and Globs <br>
1. Why might '--' be useful? <br> 
The -- acts as a break between flags and the name of the argument, as in this case, the name of the file begins with a hyphen like a flag. <br>
2. Read man ls and write an ls command that lists files in the following manner: <br>
ls -laht --color=auto <br>
3. Why are printenv and export different? <br>
export is a shell program, and it prints all exported variables in the shell's own format, while printenv is an external program that prints the raw environment block inherited by child processes.
Environment Variables <br>
1. Write bash functions marco and polo <br>
<img width="707" height="516" alt="image" src="https://github.com/user-attachments/assets/a9fd4a59-759f-48c8-8e88-2ab88e78cb9e" />
<img width="435" height="137" alt="image" src="https://github.com/user-attachments/assets/acdc0bd7-d285-4b0d-ac61-4a36e2a3e4e7" /> <br>
Return Codes <br>
1. Write a bash script that runs the following script until it fails and captures its standard output and error streams to files and prints everything at the end. <br>
<img width="663" height="779" alt="image" src="https://github.com/user-attachments/assets/71676897-8716-4edd-87c4-56811c76ed21" />
<img width="385" height="307" alt="image" src="https://github.com/user-attachments/assets/e9bd854b-958d-4355-a1ee-7c126393ac73" /> <br>
Signals and Job Control <br>
1. Start a sleep 10000 job in a terminal, background it with Ctrl-Z and continue its execution with bg. Now use pgrep to find its pid and pkill to kill it without ever typing the pid itself. <br>
<img width="507" height="247" alt="image" src="https://github.com/user-attachments/assets/14ef2cc6-c6e1-4137-ab02-fe928c2f580c" />
2. Write a bash function called pidwait that takes a pid and waits until the given process completes. <br>
<img width="561" height="536" alt="image" src="https://github.com/user-attachments/assets/392749f0-0b95-45b8-bfab-b48f12995600" />
Files and Permissions <br>
1. Write a command or script to recursively find the most recently modified file in a directory. More generally, can you list all files by recency? <br>
find . -type f -printf '%T@ %p\n' | sort -nr | head -n 1 | cut -d' ' -f2- <br>
Terminal Multiplexers <br>
1. I use ghostty instead of tmux as my terminal on all of my machines. It can do split and tiled windows and can use plugins. I assume whoever is looking at this is familiar with it. <br>
Aliases and Dotfiles <br>
1. Create an alias dc that resolves to cd for when you type it wrong. <br>
Usecase? I made an alias for something that I will actually use. <br>
<img width="904" height="211" alt="image" src="https://github.com/user-attachments/assets/70da11e7-a675-455f-a278-d0995cb607be" />
2. Get your top 10 most used commands and consider writing shorter aliases for them. <br>
<img width="465" height="174" alt="image" src="https://github.com/user-attachments/assets/883f1df0-33e8-4251-beff-528e24d581cc" /> <br>
3. Create a folder for your dotfiles and set up version control. <br>
<img width="676" height="332" alt="image" src="https://github.com/user-attachments/assets/732f31f8-9365-4b4c-8739-249ed38c53be" /> <br>
4. Add a configuration for at least one program <br>
I have added my bashrc file to the dotfile, which is saved on a github repo. <br>
<img width="923" height="318" alt="image" src="https://github.com/user-attachments/assets/1bfdda1d-0b96-462f-bf6f-afd876d3ac15" /> <br>
5. Set up a method to install your dotfiles quickly on a new machine <br>
I wrote a script that replaces a bashrc file with mine shown above.
<img width="1151" height="851" alt="image" src="https://github.com/user-attachments/assets/94289026-4a12-4b86-9765-2eadc0499e09" /> <br>
This new VM has my bashrc file after cloning the repo and running the install script <br>
<img width="1142" height="1050" alt="image" src="https://github.com/user-attachments/assets/a7c54054-0aa4-40d9-8f59-8c3cbc4610f4" /> <br>
Exercises 6,7,8 completed as part of the above process. <br>
Remote Machines <br>
1. Go to ~/.ssh/ and check if you have a pair of SSH keys there. <br>
<img width="715" height="482" alt="image" src="https://github.com/user-attachments/assets/fb40b78c-5555-432c-9733-66acbb8aea6d" /> <img width="794" height="249" alt="image" src="https://github.com/user-attachments/assets/43d96292-6693-4096-836b-b78225b49f23" /> <br>
2. Edit .ssh/config <br>
 <img width="484" height="177" alt="image" src="https://github.com/user-attachments/assets/5b405426-0ebb-4259-a284-3621daa7bd73" /> <br>
3.Use ssh-copy-id vm to copy your ssh key to the server.<br>
<img width="800" height="342" alt="image" src="https://github.com/user-attachments/assets/c52b64a4-e616-450b-8b0d-51095322704e" /> <br>
4.Start a webserver in your VM by executing python -m http.server 8888. Access the VM webserver by navigating to http://localhost:9999 in your machine. <br>
<img width="495" height="74" alt="image" src="https://github.com/user-attachments/assets/db936b82-8250-43ad-b399-e7568d11ec46" />
<img width="1282" height="776" alt="image" src="https://github.com/user-attachments/assets/4018446b-999f-4ff7-857e-659b901476f6" /> <br>
5. disable password authentication by editing the value of PasswordAuthentication. Disable root login by editing the value of PermitRootLogin. Restart the ssh service with sudo service sshd restart. Try sshing in again. <br>
<img width="567" height="60" alt="image" src="https://github.com/user-attachments/assets/45e522a7-f7ef-455b-9d55-a48ff94c3ff7" /> <br>
6. Install mosh in the VM and establish a connection. Then disconnect the network adapter of the server/VM <br>
<img width="1001" height="675" alt="image" src="https://github.com/user-attachments/assets/88cf3ec7-0085-41fb-8e80-5e9061eccd45" /> <br>
<img width="806" height="636" alt="image" src="https://github.com/user-attachments/assets/b52c5fdf-bcf9-4d68-9aab-91b68d506047" /> <br>
Mosh after disconnecting and then after reconnecting. It was able to recover fine. 
7. Look into what the -N and -f flags do in ssh and figure out a command to achieve background port forwarding. <br>
The command is ssh -Nf vm. <br>




 







