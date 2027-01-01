1. Compare the experience of coding by hand, using AI autocomplete, inline chat, and agents by doing the same programming task four times. (why?) <br>
<img width="803" height="747" alt="image" src="https://github.com/user-attachments/assets/835921bb-73cb-492b-82d1-02191de0c3f3" /> <br>
this gave me results instantly, but I could not chose as many details. <br>
<img width="723" height="513" alt="image" src="https://github.com/user-attachments/assets/0a9cffeb-cbac-4ba8-88dd-a83a2d2a895b" /> <br>
Writing code by hand took more time, and required me to look up a lot of syntax. <br>
<img width="768" height="600" alt="image" src="https://github.com/user-attachments/assets/f7f5fb7e-89e9-431b-8fe4-7cf957bf88e6" /> <br>
Using AI autocomplete was easier as I did not need to memorze the syntax. However sometimes it autocompleted to things I did not want. <br>
<img width="762" height="670" alt="image" src="https://github.com/user-attachments/assets/4e5ad351-4bb1-482d-90ad-e426fef984db" /> <br>
Using Inline chat lets you edit precisely after you have already written something. <br>
2. Use an AI coding agent to navigate an unfamiliar codebase. 
I made this GNOME extension a while back. I am asking an agent to debug it and offer suggestions on how to improve it.<br>
<img width="1687" height="932" alt="image" src="https://github.com/user-attachments/assets/890c6696-d5ed-461d-8fbb-4461972f1581" /> <br>
3. Vibe code a small app from scratch. Do not write a single line of code by hand. <br>
This is the strangest and most pointless exercise I have ever done... <br>
https://github.com/taiyoson2742/slopPaint/ <br>
4. For your coding agent of choice, create and test an AGENTS.md, a skill, and a subagent. Think about when you’d want to use one of these versus another. <br>
Codex Agent: <br>
<img width="814" height="385" alt="image" src="https://github.com/user-attachments/assets/10610f5b-b84e-4ab0-84fa-234a28db08fb" /> <br>
Skill <br>
<img width="1880" height="970" alt="image" src="https://github.com/user-attachments/assets/33cbbd32-df14-4508-9288-15a1cb80cb4f" /> <br>
Subagent <br>
<img width="819" height="350" alt="image" src="https://github.com/user-attachments/assets/280c98f5-bae0-4e2a-bd3d-4f2d8c797484" /> <br>
Skills can be used if I have already figured out a workflow for a project, and I need to repeat this workflow multiple times without having to provide a large prompt every time. Subagents are for when you require tasks to be done simultaneously. Agents are the configuration file for the subagents. <br>
5. Use a coding agent to accomplish the same goal as in the Markdown bullet points regex exercise from the Code Quality lecture. Does it complete the tasks via direct file edits? What are the downsides and limitations of an agent editing the file directly to complete such a task? <br>
<br> The edited version of the lecture notes can be found here: https://github.com/taiyoson2742/missing-semester-exerciese/blob/main/EDITEDcode-quality.md <br>
Although the agent completed the task, direct file editing has downsides such as the risk of rewriting a whole file, altering metadata or formatting, or touching files beyond the requested one. <br>
I prompted the agent with this message: "Replace all markdown bullet markers on this page with * bullet markers. Note that just replacing all the “-“ characters in the file would be incorrect, as there are many uses of that character that are not bullet markers. Without using direct file edits. Analyze the requested change only. Do not write, modify, create, delete, or apply changes to any files; do not run commands that alter the workspace." <br>
6. Get yolo mode running on your machine. <br>
<img width="800" height="636" alt="image" src="https://github.com/user-attachments/assets/4b40c7a0-d7a8-46aa-8675-9a25b2a95ace" /> <br>











