## Basic Shell Script
jfds

`#!/bin/sh`
`# This is a comment!`
`echo Hello World	# This is a comment, too!`

dsfioj



## Shell Script for Automating Mouse Clicks and Key Presses

Using a handy command-line application called [Cliclick](https://href.li/?https://www.bluem.net/en/mac/cliclick/) you can automate keypresses and clicks. This is a useful tool for permanent interactive installations. For example, you could use it to click off dialog boxes on startup, or click on specific windows that need to be brought to the front most application, etc. Here is a quick demo to get started.

For Mac users you’ll need to install [Homebrew](https://href.li/?https://brew.sh/).
After you have installed this tool you can quickly and easily download and install other handy command-line applications in this case Cliclick.
Open up Terminal, type the following brew install cliclick
You should be able to run the command cliclick -h and you’ll be given a list of all the commands you can use with this application.
Now while still in terminal navigate to an appropriate directory in my case the desktop will do. Run the command touch myNewCliclickApp
Run the command chmod u+x myNewClickApp to make that file you just created an executable.
Open up and text editor in my case [Sublime Text](https://href.li/?https://www.sublimetext.com/) and open the file you just created and write the following in that document:

`#!/bin/sh`

`echo "Cliclick is clicking and writing on your page!”`

`cliclick c:640,320;`

`cliclick t:“Hello I’m your computer writing by myself in your text editor”`

`cliclick kp:enter`

`cliclick t:“Nothing weird about this at all”`



and now ‘Save’

IMPORTANT NOTE: Before running this script open up a blank 'Sublime Text’ text document and maximize it’s window. What this script will do when you run it is first click on the center of your page i.e. my screen resolution is 1280 X 640 / 2 = 640 X 320

Now in terminal you can run the command ./myNewCliclickApp and it will run the script you just wrote.
It should work [something like this](https://href.li/?https://giphy.com/gifs/l41JNL5AK3x02uviU)

## Multi-Remote Application Open
In this entry I’m going to describe how to remotely open an application for multiple computers on the same local network. In order to do this you will need to utilize a few different tools called [SSH Pass](https://href.li/?https://gist.github.com/arunoda/7790979) and [SSH Sudo](https://href.li/?https://code.google.com/archive/p/sshsudo/). This is specifically for Mac OSX. To do this for windows it is a much more difficult approach using Powershell (as far as I know).

Install SSH Pass: This is required in order to utilize SSH Sudo which is the main script you will need in order for this to work. So go ahead and open up terminal and type the following:

(note: You will need [Homebrew](https://href.li/?http://brew.sh/) for Mac OSX)

brew install [https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb](https://href.li/?https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb)
Download SSH Sudo: This is the main tool that will allow us to send a command, enter our password once, then have that command automate without having to enter the password again on multiple computers on the same network. Note: For each computer you want to run a command remotely on, they will require the same username and password for this script to execute. I will go through that setup later in this entry.

You’ll first need to [download](https://href.li/?https://code.google.com/archive/p/sshsudo/downloads) the sshsudo script.

Now, place this somewhere accessible. Example:

~/Desktop/ShellScripts/sshsudo

Now that you have downloaded the file you need to make the script executable by running the following command in terminal.
chmod +x ~/Desktop/ShellScripts/sshsudo

3.Setup Computers: As I said previously, we will only be using Apple computers for this so that is what I will be describing.

Go to System Preferences >> Users and Accounts.
Unlock to make changes using your admin credentials.
Click on the + sign to add a new user.
It is very important that all your computers have the same username and password, also they should all have admin access, which is just a check box when creating a new user.
Now that you have created a new user open System Preferences >> Network and write down your IP address. You’ll need this to access the computer later.
Make sure every computer you set up is connected to the same Wifi or LAN network.
Place an application or file on your ~/Desktop/SomeFileToTest.app
4.Run Terminal Commands across Multiple Computers: Now that you have installed SSHPass, SSHSudo, and set up all your computers on the same network with the same usernames and passwords it’s time to run a command across all of them with ease. Do the following:

Create a file within the directory of your sshsudo file. Open up terminal and do the following:

cd ~/Desktop/ShellScripts/

touch myAppRunner

chmod u+x myAppRunner

Now you should have a file in the directory that you can run. If you double click on myAppRunner nothing will happen because we need to give it some code to work with. Open myAppRunner in a text editor like [Sublime](https://href.li/?https://www.sublimetext.com/) Text or Xcode.
Enter the following code in myAppRunner and click save.
#!/bin/sh
IP[0]=192.168.1.1 # Computer 1
IP[1]=192.168.1.2 # Computer 2
IP[2]=192.168.1.3 # Computer 3
~/Desktop/ShellScripts/sshsudo -u myUsername ${IP[0]},${IP[1]},${IP[2]} open ./Desktop/SomeFileToTest.app

Now that you have entered and saved the previous code to your myAppRunner file you can go into terminal within the same directory as myAppRunner and type the following:


open myAppRunner

You will be prompted to enter the password on the first computer, but on each consecutive one sshsudo will automatically take care of it and run the command open ./Desktop/SomeFileToTest.app *note: another great way to test is change that last command to say “My computer speaks”