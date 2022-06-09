# Cloning/Setting Up repo: 
i. cd into the preferred folder on terminal  
ii. Go onto the official-website repo, click the green "code" button,  
and copy the link under either "HTTPS" or "SSH"
<img width="1129" alt="Screen Shot 2022-06-09 at 11 50 33 AM" src="https://user-images.githubusercontent.com/106450593/172890792-a1327061-c37c-405a-9d20-0196bfb15869.png">  
iii. In the terminal, run the commands  
a. "git clone [copied link]"  
b. npm install  
c. npm start  

# Branches:  
i. Before editing the website to implement/change a feature, create a new branch named  
"[your name]--[the page you are changing]-[the section of the page you are changing]"  
by running the command "git branch [name of branch]"   
ii. Go into this branch by running the command "git checkout [name of branch]". You can  
now edit the website and still pull changes made to the main branch while saving your 
progress.

# Pushing:  
i. Go into the main branch by running the command "git checkout main"  
ii. Pull changes made to the main branch by running "git pull main"  
iii. Go back into the branch where you made changes by running "git checkout [name of your branch]"  
iv. Run the command "git add -A"  
v. Commit and add a message by running the command "git commit". Another screen will appear on the terminal.  
a. Press the "i" key  
b. Type a commit message describing any changes made/features implemented  
c. Press the "esc" key  
d. Type ":wq" and then press the "enter" key  
vi. Run the command "git push"  

# Pull Requests:  
i. Navigate to the official-website GitHub page  
ii. Click on branches   
<img width="1140" alt="Screen Shot 2022-06-09 at 12 15 21 PM" src="https://user-images.githubusercontent.com/106450593/172895961-9412af7e-671f-4b43-8a18-da3d5f984b7c.png">  
iii. Clicking the "New pull request" button in the row of your new branch  
<img width="1465" alt="Screen Shot 2022-06-09 at 12 17 32 PM" src="https://user-images.githubusercontent.com/106450593/172896045-314361dc-254f-4aea-9988-30d8e4135961.png">  

