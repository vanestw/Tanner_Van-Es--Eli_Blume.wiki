# Git Instructions 

We start with two options.

1. We can open up a terminal window. This allows us to access the shell. The shell is a command-line interface program. It takes commands from user as an input, processes the commands, and prints the output to the display. 

2. We can install a graphical user interface. A popular one is [GitHub Desktop](https://desktop.github.com/), and since we will be working directly with GitHub is a great pick. This application works on Mac and Windows and may be the better choice for most.

On Windows, first install [Git](https://git-scm.com/download/win). Then open up the program Windows PowerShell. 

On Mac you will first need to install the Homebrew package manager. You can do so by opening the program Terminal and run this command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

[Learn more about Homebrew here](https://brew.sh/)

After Homebrew is installed, you need to install the git package. To do so just run the following command in Terminal:

```homebrew
brew install git
```

Before we are able to create a new directory and clone the repository onto your machine, you must do two things.

1. Go to github.com and create an account.

2. Within powershell or terminal type the following commands:

```bash
git config --global user.email "your school email address"
git config --global user.name "your group members names"
```

That that is git is configured correctly and will be attached to each commit your group makes, so we know who made which commit! 

Awesome, now we can create a directory and clone the repository! Type the following into powershell or terminal:

```bash
mkdir ClassProject 
cd ClassProject
```

That successfully created a new directory named ClassProject and moved us into it, so now our current working directory is ClassProject. Now we need to clone a copy of our Git repository in order to work directly with it. To do that type in:

```bash
git clone --single-branch <group name> https://github.com/nschmidtfrcc/CSC1061FA23.git
```

Now you have a local copy of the codebase on your machine, and can be opened via your favorite IDE, just navigate to the ClassProject directory like you would any directory and start the project. You can now begin freely working on your code. 

But the beauty of Git lies in its ability to share and help *version* our code. 

There are three main levels of Git that is important to understand. The **local repository**, the **staging area**, and the **remote repository**. 

The local repo is what we cloned earlier. The staging area is something we have not came across. After you have written some code you can add the changes you have made to the staging area. The staging area is a place for the files that you have made changed to to sit before you are ready to commit them into the remote repo. To add modified files into the staging area so they are ready for a commit, come back to your Terminal or PowerShell window and run:

```bash
git add <filenames>
```

You may also run:

```bash
git add .
```

The `.` is referring to the current directory and will add every file within your current working directory to be tracked.

Some IDEs will prompt you when they detect that you are in a Git repository, and if you allow the IDE to, through the prompts, it will help abstract some of these command-line commands. 

After adding files to the staging area it is a good idea to write a commit for those files so we can push them into the remote repository. It is important that your commit message clearly explains what you have modified or added, so one of your peers/group members can see what you have done.

In Terminal or PowerShell you can type in the following command:

```bash
git commit -m "Your commit message here"
```

Finally, we can push our changes into the remote repository. To do so run:

```bash
git push origin <group name>
```