# Hey there **Temporary fiend**

> In this quick tutorial I will teach you the basics of git and working with git projects.

# What is git and github?

## lead-in and motivation

>Imagine that you are working on one project in a team. We as people tend to separate our work into different parts and then combine them at the end. 
>  But are you really sure that when you combine them it will work together? Or are you sure that you or some other *"Pepa"* won't make a mistake while he is working?
>  That is where git comes in. 

## Git
>Git by in it's core is a tool that helps you create different versions(iterations) of your project. Think of it as a combination between time machine and historical archive.
>  It allows you to go back in time and see what was changed, when and by whom. Furthermore when looking back in time you can decide that the previous version was better and you can revert all the changes that were made after that version.
>  To increase the safety of your project you can create so called *"branches"*, that separate your work from the main project. So for example you made a working engine in a car, you made proper wheels, and now you decide to connect them together. So you just create a branch and start working on the connection. If you make a mistake, you can just delete the branch and go back to the previous version of the project. 

## Github
>Now then what is github? Well at some point you would like to share your project with the rest of your team for collaboration.
>  That is github's job. Think of it as a *"Google drive"* for your git projects. 
>  It allows you to upload your project to the cloud and share it with your team, and even the whole world!

>If you are more curios you can read into [documentation](https://docs.github.com/en), it's surprisingly good.

# How to use git and github?

## Prerequisites
> To use git and github you need to have a github account. You can create one at [this link](https://github.com/signup)
> Now it's time to choose a side 0_0

## Git thru command line + text editor(bright side)

>This is the best way to work with git. Even though it is painful at the beginning, it will pay off in the long run.
>  You will be able to do everything with git and github, and you will be able to work with any project anywhere where there is a command line (terminal).
>  The prerequisites for each system are different, but I will try to cover the most common ones.

### Windows
> This is the way I was using git on windows, but there are definetly many other ways to do it.

1. Install [git for windows](https://gitforwindows.org/)
2. Install text editor of your choice. (you can even use notepad, but I reccomend something with minimal syntax highlighting like [notepad++](https://notepad-plus-plus.org/) or [sublime text](https://www.sublimetext.com/))
3. Getting temps_website repository
    1. open your installed git bash (git for windows)
    2. navigate to the folder where you want to download the repository
        1. use `cd` command to navigate to the folder e.g. `cd C:\Users\YourName\Documents\`
        2. use `ls` command to see the files in the folder
        3. using `..` symbolizes one folder up so `cd ..\..\` will go two folders up
    3. use `git clone` command to download the repository, for simplicity I will leave one command here, but if you are curious look into *"ssh"*
        - `git clone https://github.com/GlycerolVeinz/temps_site.git`
4. Open the repository in your text editor
5. and you are all set up!

### Linux

1. Install git (I'm on ubuntu distro so I will use apt)
    - `sudo apt install git`
2. Install text editor of your choice. (you can even use notepad, but I reccomend something with minimal syntax highlighting like [notepad++](https://notepad-plus-plus.org/) or [sublime text](https://www.sublimetext.com/))
    - Step 2 is optional you should have `vim` preinstalled but it is a little more complicated to use.
3. Getting temps_website repository
    1. open your terminal (usually Ctrl+Alt+T)
    2. navigate to the folder where you want to download the repository
        1. use `cd` command to navigate to the folder e.g. `cd ~/Documents/`
        2. use `ls` command to see the files in the folder
        3. using `..` symbolizes one folder up so `cd ..\..\` will go two folders up
    3. use `git clone` command to download the repository, for simplicity I will leave one command here, but if you are curious look into *"ssh"*
        - `git clone https://github.com/GlycerolVeinz/temps_site.git`
4. Open the repository in your text editor
5. and you are all set up!

### MacOS
1. Install git 
    - `brew install git`
2. Install text editor of your choice. (you can even use notepad, but I reccomend something with minimal syntax highlighting like [notepad++](https://notepad-plus-plus.org/) or [sublime text](https://www.sublimetext.com/))
3. Getting temps_website repository
    1. open your terminal (usually Ctrl+Alt+T)
    2. navigate to the folder where you want to download the repository
        1. use `cd` command to navigate to the folder e.g. `cd ~/Documents/`
        2. use `ls` command to see the files in the folder
        3. using `..` symbolizes one folder up so `cd ..\..\` will go two folders up
3. use `git clone` command to download the repository, for simplicity I will leave one command here, but if you are curious look into *"ssh"*
    - `git clone https://github.com/GlycerolVeinz/temps_site.git`

## Github thru GUI + text editor(neutral)
> This is the second best way to work with git. It allows to keep local changes separate from the remote project, and it is easier to use than the command line.

1. Install [Github Desktop](https://desktop.github.com/)
2. Install text editor of your choice. (you can even use notepad, but I reccomend something with minimal syntax highlighting like [notepad++](https://notepad-plus-plus.org/) or [sublime text](https://www.sublimetext.com/))
3. Getting repository started
    1. open your installed Github Desktop
    2. click on `File` -> `Clone repository`
    3. select the repository from the list (if I added you as a collaborator) or paste the URL of the repository
4. open the repository in your text editor
5. and you are all set up!

## Github thru website directly (dark side)
> This is the worst way to work with git. It is limited, the text editor is as plain as it gets. But the worst part is that you can mess up everything very easily without even knowing it.

1. Go to the repository on github
2. You are all set up! (well just click the file you want to edit and click the pencil icon in the top right corner)

## After you are set up
> Now that you are set up I will show you the main workflow of our project. Where to put your files, what places you shouldn't touch, and how to upload your changes to the repository.
>  I will also show you how to use git and github in the command line, but I will not go into details. If you want to learn more about git and github, I recommend reading the [documentation](https://docs.github.com/en).