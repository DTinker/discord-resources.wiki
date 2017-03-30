#### NOTE: This tutorial is intended for those that do not quite understand the installation instructions on the BeautifulDiscord repository, or are having issues while trying to install it.

**NOTE:** If you get a `Syntax Error` when running any command, it means you are in the Python REPL. Type in `exit()` and then run the command again.

### Installing BeautifulDiscord
#### 1. Install Python

BeauifulDiscord is created in the Python programming language, and as such you must install it.
Open <https://www.python.org> in your preferred web browser and download the latest version.
Install Python and at the end there should be an option that says something along the lines of `Add to PATH`. If you don't check this, it'll make a future step slightly harder.

#### 2. Install BeautifulDiscord

[Open a command prompt/terminal](#opening-a-command-prompt), and enter `python -m pip install -U https://github.com/leovoel/BeautifulDiscord/archive/master.zip`, this will download and install BeautifulDiscord so that you can use it. If you did not add Python to PATH, navigate to the directory of where Python is installed and run the command.

If you get an error which says `Unable to find vcvarsall.bat`, you may need to download and install the [Microsoft Visual C++ Compiler for Python 2.7
](https://www.microsoft.com/en-us/download/details.aspx?id=44266). If the error persists, follow the next steps.

If you get an error while installing that says something along the lines of `Microsoft Visual C++ 14.0 is required`, follow these steps.

 **A.** If you do not have Visual Studio 2015 installed, go to <http://landinghub.visualstudio.com/visual-cpp-build-tools> and download the Visual C++ Build Tools 2015. When it's done installing, run `python -m pip install -U https://github.com/leovoel/BeautifulDiscord/archive/master.zip` again and it should work.

 **B.** If you do have Visual Studio 2015 installed, it's a little bit harder.
  - Open up the 'Change or remove a program' dialog, and find something along the lines of `Microsoft Visual Studio 2015` in the list. Double-click it and a dialog will appear. Press `Modify` then select `Programming Languages > Visual C++ > Common Tools for Visual C++ 2015`. Press Ok and wait for it to install. This'll take a while.
  - When it's finished installing, run `python -m pip install -U https://github.com/leovoel/BeautifulDiscord/archive/master.zip` again and it **SHOULD** work.

#### 3. Apply BeautifulDiscord

Make sure that you have the version(s) of Discord that you would like to have BeautifulDiscord applied to, and in the command prompt, type `python3 -m beautifuldiscord` and it will generate a css file for you to edit. Alternatively, you can use `python3 -m beautifuldiscord --css path/to/your.css` and it'll automatically detect the open Discord instances and apply itself to them.

#### 4. Reapplying

In the event that a Discord update causes BeautifulDiscord to unload, or it unloads in a crash, you can easily reapply it by following the instructions in step 3, as BeautifulDiscord is fairly forwards-compatible.

### Opening a command prompt
#### On Windows
Press `Windows Key + R` to open the run dialog, type `cmd` and press Enter.

#### On Mac
Open Finder, Select Utilities under the Applications tab, then double-click on Terminal.

#### On Linux
This varies depending on what Linux distribution you are using, but if you are using Linux you should know. It is probably in your applications under System tools.