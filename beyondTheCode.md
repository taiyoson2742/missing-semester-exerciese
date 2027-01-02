1. Find examples of some of the comment types mentioned in the lecture: a useful TODO, a reference to external documentation, a “why not” comment explaining an avoided approach, or a hard-learned lesson. What would be lost if that comment was not there? <br>
curl's TODO shows what is yet to be completed. Without it contributors might not know what is already made and will not make duplicates. For example the TODO tracks what is still missing for releasing full support for Windows. <br>
In CODE_STYLE.md, there is a "why not" comment which tells contributors to not use // for comments and instead use /* */ instead so that they will write all code in C89 syntax preventing new contributions being written in multiple versions of C. <br>
2. Pick an open-source project you’re interested in and look at its recent commit history. Find one commit with a good message that explains why the change was made, and one with a weak message that only describes what changed. For the weak one, look at the diff and try to write a better commit message following the Problem → Solution → Implications structure. <br>
https://github.com/magic-wormhole/magic-wormhole.rs <br>
Example of a good message: <br>
<img width="753" height="325" alt="image" src="https://github.com/user-attachments/assets/e60d85da-9e5d-444c-b5db-765129a26142" /> <br>
Example of bad message <br>
<img width="1144" height="967" alt="image" src="https://github.com/user-attachments/assets/a5f0182f-25e6-4a18-af02-949572adf89f" /> <br>
Improved message <br>
code: drop async-tls TLS backend in favor of futures-rustls <br>
<br>
Remove the `tls` feature (backed by `async-tls`) from the library and CLI, leaving the `futures-rustls-*` features as the only way to enable encrypted WebSocket connections. The async-tls backend was being replaced by futures-rustls, so keeping both added dependency surface and maintenance burden for no benefit. This is a breaking change for users of the `tls` feature, so bump the workspace to 0.9.0-alpha.1 and document the removal in the changelog. <br>
3. Compare the READMEs of three GitHub projects with 1000+ stars. Are all of them equally useful? <br>
https://github.com/magic-wormhole/magic-wormhole.rs/blob/main/README.md <br>
This README does not contain many installation instructions. <br>
https://github.com/Mcrich23/Container-Compose/ <br>
The container compose readme is mostly useful, but I think the contribution section can be omitted, as it is just the basic GitHub repository contribution process. <br>
https://github.com/fastfetch-cli/fastfetch <br>
The star history and the FAQ section could probably be omitted or put in a separate file. <br>
4. Find an open issue on a project you use. Evaluate the issue against the criteria from the lecture: does it seem like it values the maintainer’s time and contains all the information necessary to debug it, or do you expect that the maintainer may need to go multiple rounds of questions with the submitter to get to the root problem? <br>
https://github.com/fastfetch-cli/fastfetch/issues/2957 <br>
This issue provides almost no info as to why or what causes this bug to happen, and would need several rounds of info.<br>
5. Think of a bug you’ve encountered in software you use (or find one in an issue tracker). Practice creating a minimal reproducible example: strip away everything unrelated to the bug until you have the smallest case that still demonstrates the problem. Write up what you removed and why. <br>
https://github.com/niri-wm/niri/issues/4980 <br>
I also have this same bug when using this window manager. In a test environment, I made sure only the GTK4 IME was running to avoid conflicts with other sources, and did a fresh install of ghostty. I also then tried input on a plain GTK4 text box to see if the problem was specific to ghostty. <br>
6. Find a merged pull request on a project you’re familiar with that has substantive review comments. Read through the review. Were all the comments equally productive? If you were the PR author, how would you find the experience of getting all those comments?  <br>
https://github.com/pop-os/cosmic-viewer/pull/124 <br>
The comments were straight to the point, and if I were the PR author, I think I would be able to get to the comments fine. However, more details would be nice. 
7. Go to Stack Overflow and find a question in a technology you know that has a highly-voted answer. Then find one that was closed or heavily downvoted. Compare them against the advice from the lecture; was it predictable which question would get better answers? <br>
https://stackoverflow.com/questions/47017212/eliminate-first-and-last-white-spaces-or-tabs-in-linux <br>
This question provides lots of details regarding the problem as well as the circumstances. At the time this question was asked, the answer was not as commonly known, leading to very helpful answers. (Today, knowing how to exit vim is one of the most well-known jokes ever, making this question less good if asked today) <br>
https://stackoverflow.com/questions/47017212/eliminate-first-and-last-white-spaces-or-tabs-in-linux <br>
This question gets downvoted and worse answers because it is too similar to other questions and because of how simple it is and how little information is given. 





 

 
