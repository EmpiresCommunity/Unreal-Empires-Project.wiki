## Current Unreal Version

The Current Unreal Version is 5.1


## Pre Requesitites

These are things you need to access the Unreal Engine Empires project

* Unreal Engine Launcher: https://www.unrealengine.com/en-US/download
* git for windows: https://gitforwindows.org/
* .net framework 6 and 7
 * https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.20-windows-x64-installer
 * https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-7.0.9-windows-x64-installer
* Visual Studio 2022 Community: https://visualstudio.microsoft.com/vs/community/

If you are very familiar with git, you can use any git client you want.  If you are not familiar with git, please use git extensions:
http://gitextensions.github.io/

This allows me to help you when you run into issues.  If you feel like you're ever gonna need help, please just use git extensions.  

## Setup Process

1) With the Unreal Launcher, download the version of unreal engine listed above.
2) Clone the Empires project on git.  Joining the project will get you access to the project git repository.
3) Once both are downloaded, navigate to the empires project directory and run "CompileProjectAndEditor.bat".  Wait for it to complete.  This may take a bit of time.
4) If the CompileProjectAndEditor.bat succeeds, run "Start Editor.bat". 


## Workflow

When you start to work on the project, please "Pull" the latest from git.  This can be done with the Pull button (a blue down arrow) in git extensions.  If you do not pull before you begin working, you may run into issues later.

Run "CompileProjectAndEditor.bat" every time you pull.  This will ensure any code changes are compiled.  You may see blueprints having errors if you fail to do this.

Commit your work in git extensions using the "Commit" button.  Give the work a descriptive commit message.  When done, hit "Commit and Push".  Do not just "Commit", we wont be able to see it if you skip the push step.

Watch the #notifies channel for if your changes build and deploy to steam.  You aren't done until that succeeds.  Not all build failures are your fault.  If it's not your fault, let Roy know and I'll figure out out. 

