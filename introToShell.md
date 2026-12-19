1. Run command echo $SHELL <br>
<img width="375" height="52" alt="image" src="https://github.com/user-attachments/assets/284d7b36-0ade-4e46-a188-27b3b8b3e09c" /> <br>
2. What does the -l flag to ls do? What do the first 10 characters of each line mean? <br>
The -l flag makes the output of ls into a long list format. The first 10 characters of each line are the file type, owner/user permissions, group permissions, and other/world permissions <br>
3. What is a glob? <br>
A glob is a pattern used to match filenames with wildcards. In the case of find ~/Downloads -type f -name "*.zip" -mtime +30, it looks for files ending in .zip. <br>
4. What’s the difference between 'single quotes', "double quotes", and $'ANSI quotes'? <br>
Single quotes take everything inside as is, and instructions have no effect. Double quotes preserve the literal value of most characters, but characters such as '\' retain their purpose. $ANSI quotes decodes the string according to ANSI C standards and then treats the result as if it were enclosed in single quotes. <bp>
5. Run ls /nonexistent /tmp and redirect stdout to one file and stderr to another. How would you redirect both to the same file? <bp>
You do this by running ls /nonexistent /tmp &>all.txt <br>
<img width="1398" height="443" alt="image" src="https://github.com/user-attachments/assets/6eb2b65b-3c40-448a-8ef8-70130a4a48d1" /> <br>
6. Write a one-liner that creates /tmp/mydir only if it doesn’t already exist. <br>
[ -d /tmp/mydir ] || mkdir /tmp/mydir <br>
7. Why does cd have to be built into the shell itself rather than a standalone program? <br>
cd must be a shell builtin because it changes the shell process's own working directory, and a standalone program cannot do this. <br>
8. Write a script that takes a filename as an argument ($1) and checks whether the file exists using test -f or [ -f ... ]. It should print different messages depending on whether the file exists. <br>
<img width="373" height="209" alt="image" src="https://github.com/user-attachments/assets/c52d3a67-ae05-4c72-9278-4db0dd86d201" /> <br>
9. Now run chmod +x check.sh and try again. Why is this step necessary? <br>
chmod +x is needed, as it adds the execute permission to a file, allowing it to be run as a program or script. <br>
10. What happens if you add -x to the set flags in a script? <br>
This will print each command to stdrr after expansion and before execution. <br>
11. Write a command that copies a file to a backup with today’s date in the filename <br>
cp notes.txt "notes_$(date +%Y-%m-%d).txt" <br>
12. Modify the flaky test script from the lecture to accept the test command as an argument instead of hardcoding cargo test my_test <br>
<img width="554" height="718" alt="image" src="https://github.com/user-attachments/assets/8f405e83-6a00-49d9-8421-9e32bf64874e" /> <br>
13. Use pipes to find the 5 most common file extensions in your home directory <br>
find ~ -type f -name '*.*' | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -n 5 <br>
14.  Use find and xargs together to find all .sh files in a directory and count the lines in each with wc -l. Bonus: make it handle filenames with spaces. <br>
find /path/to/dir -type f -name '*.sh' -print0 | xargs -0 wc -l <br>
15. Use curl to fetch the HTML of the course website (https://missing.csail.mit.edu/) and pipe it to grep to count how many lectures are listed. <br>
<img width="1508" height="56" alt="image" src="https://github.com/user-attachments/assets/3f7b7921-9df7-4987-8b16-398ceae6b437" /> <br>
16. Fetch the sample data at https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json with curl and use jq to extract just the names of people whose version is greater than 6. <br>
<img width="1455" height="916" alt="image" src="https://github.com/user-attachments/assets/0ef9ddf1-d2fc-4c24-8b78-a1add015760f" /> <br>
17. Write an awk command that prints only lines where the second column is greater than 100, and swaps the first and third columns. <br>
<img width="1170" height="77" alt="image" src="https://github.com/user-attachments/assets/27ebdbd6-c058-43dd-ac90-88e8f367e427" /> <br>
18. Dissect the SSH log pipeline from the lecture: what does each step do? Then build something similar for most used shell commands in bash history. <br>
ssh myserver '...' runs the quoted command on the remote host and streams its stdout back to the local shell via grep, | sed -E 's/.*Disconnected from.... extracts users that were followed by "Disconnected from " and the respective ip host. sort | uniq -c sorts and counts the users. From there, extract just the top 10 names and join into one line with  | sort -nk1,1 | tail -n10 \ | awk '{print $2}' | paste -sd, <br>
<img width="772" height="285" alt="image" src="https://github.com/user-attachments/assets/f08fea85-0d66-41e3-8c49-f2bfe828cce3" /> <br>


 




 

   

