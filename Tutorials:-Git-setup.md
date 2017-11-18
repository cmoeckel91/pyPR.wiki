If you are new to git, here is a quick overview. 

Git is a version control tool, that allows you to develop and share code with a team while assuring traceability of the project. 

# Installing git
* Most systems already have git included, so type git in your terminal. If you don't get an error message you are good to go. 
* Otherwise download it for your platform from the [git - website](https://git-scm.com/downloads)

# Setting up git 
* Username under which your contribute to the project <br/>
    * `git config --global user.name "user name"`
* Email, serves as a key <br/>
    * `git config --global user.email "email@example.com"`

# Setup access  
* Generate a SSH-key and forward it to Chris, so I can give you access 
    * `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
    * for already existing public keys  `cat ~/.ssh/id_rsa.pub` 


