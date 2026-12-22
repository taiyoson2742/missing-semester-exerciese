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
<img width="676" height="332" alt="image" src="https://github.com/user-attachments/assets/732f31f8-9365-4b4c-8739-249ed38c53be" />
4. Add a configuration for at least one program <br>








