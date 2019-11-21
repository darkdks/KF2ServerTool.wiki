### CMD Version compiled to Linux (KF2ServerToolCMD)
Go to <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/KF2ServerToolCMD">code/KF2ServerToolCMD</a> and download the file.

# Install KF2ServerToolCMD for linux

- Put the KF2ServerToolCMD inside the server folder
- Launch it from terminal with -list argument (./KF2ServerToolCMD -list)
- A new file called KF2ServerToolCMD.ini will be created in the last step. Edit this file if you dont use the default paths of KFEngine and KFGame.
- Install steamcmd: "apt-get install steamcmd" or download it from <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/steamcmd/steamcmd_linux.tar.gz">here</a> and extract for an folder (eg KF2Server/steamcmd/) 
- Configure the KF2ServerToolCMD.ini to specify it ("steamcmd.sh" relative path, "steamcmd" for global installation or the any absolute path)
- K2ServerToolCMD -help to see all available commands