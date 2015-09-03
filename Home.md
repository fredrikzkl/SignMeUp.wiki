#SignMeUp wiki

## Getting started
If you are going to be editing, testing and uploading code to this project you're going to need the following set of tools.

* A text editor
* Git client
* Node.js

### Text editor
Basically [Windows Notepad](https://en.wikipedia.org/wiki/Notepad_(software)) or [TextEdit](https://en.wikipedia.org/wiki/TextEdit) in OS X would do but [Atom](https://atom.io/) is recommended for faster and more efficient coding. If you insist on using TextEdit on the Mac, make sure you disable text formatting, go to menu “Format > Make Plain Text” (or shortcut "Command+Shift+T”).

### Git client
* [Download git here](https://git-scm.com/)
* [Git video tutorial](https://www.youtube.com/playlist?list=PL6gx4Cwl9DGAKWClAD_iKpNC0bGHxGhcx)

Git needs to be installed for running the server on you computer so download and install this first.
You will need this to be able to collaborate with the team to download and upload your code to the repository. Git has a steep learning curve so don't give up right away. If you run into an error, the easiest thing to do is just save the files you haven't uploaded in a separate folder, then delete the project on you computer and download the project again from here.
If you're having a hard time using git for uploading and downloading your code, you could try using [SourceTree](https://www.sourcetreeapp.com/) instead for that part. You will still need git to run the server on your computer so install git too!

### Node.js
* [Download Node.js here](https://nodejs.org/)
* [Node.js video tutorial](https://www.youtube.com/playlist?list=PL6gx4Cwl9DGBMdkKFn3HasZnnAqVjzHn_)

This is basically the engine behind the whole system. This will install on your computer like any program, but will allow you to use your laptop as if it were a webserver. It also includes npm, a powerful package manager which will give you access to thousands of addons for any Node.js based project.

## Getting the project on your computer
Now that you have gotten all the tools needed, it's time to get started. This will guide you through using the 'git bash' tool, which is a command line tool similar to Windows cmd.exe or OS X terminal app. If anything is confusing, I highly recommend you watch the two video tutorials above.

Step 1, navigate to the folder where you want to work on your computer. Do NOT create a folder for the project (i.e. a folder named 'SignMeUp') because git will do this. If you want the project folder to be created on your desktop, just navigate there. On Windows, I usually just find the folder, right-click it and choose "Git Bash".

Step 2, in the git console, write the following (without the '$' sign):
```bash
$ git clone https://github.com/fredrikzkl/SignMeUp.git
```
This should create a folder named 'SignMeUp' on your computer including all the project code.

Step 3, open the folder in your normal Windows folders or Finder on OS X. I'm not sure about OS X, but if you installed Atom.io, you can simply right-click in the ´SignMeUp´ folder now and choose "Open with Atom". This way, all the files and folders will be visible in a project tree on the left in Atom.