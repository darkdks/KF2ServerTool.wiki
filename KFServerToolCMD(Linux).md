## Download
Go to <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/KF2ServerToolCMD">code/KF2ServerToolCMD</a> and download the file.

# Installation

- Put the KF2ServerToolCMD inside the server folder
- Launch it from terminal with -list argument (./KF2ServerToolCMD -list)
- A new file called KF2ServerToolCMD.ini will be created in the last step. Edit this file if you don't use the default paths of KFEngine and KFGame.
- Install steamcmd: "apt-get install steamcmd" or download it from <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/steamcmd/steamcmd_linux.tar.gz">here</a> and extract for a folder (eg KF2Server/steamcmd/) 
- Configure the KF2ServerToolCMD.ini to specify it ("steamcmd.sh" relative path, "steamcmd" for global installation or the any absolute path)
- K2ServerToolCMD -help to see all available commands


## Usage
  KF2ServerToolCMD -option <value>
  Example:
  KF2ServerToolCMD -addmap 1234567891


Options:
** -addmap _<WorkshopID>_**   : Download and add map to entries

** -addmod _<WorkshopID>_ **  : Download and add mod to entries

** -config <FileName.ini> ** : Specify a custom  KF2ServerToolCMD.ini, if dont exists
    a new one will be created. Then the tool will work only with the configured KF2Game
    and KFEngine ini specified inside the custom KF2ServerToolCMD ini file.
    Also when this option is set the tool will ignore show items
    that the current config is not subscribed

** -custom <Arguments>**  : Does one o more specied steps
    Custom arguments:
    **aws=_<WorkshopID>_**  : Add specified Workshop subscribe
    **rws=_<WorkshopID>_**  : Remove specified Workshop subscribe
    **ame=_<MapFileName>_** : Add specified Map Entry
    **rme=_<MapFileName>_** : Remove specified Map Entry
    **amc=_<MapFileName>_** : Add specified Map In Map Cycle
    **rmc=_<MapFileName>_** : Remove specified Map In Map Cycle
    **adl=_<WorkshopID>_**  : Download specified Workshop map or item to cache
    **rdl=_<WorkshopID>_**  : Remove specified Workshop map or item to cache

    Example: KF2ServerToolCMD -custom ame=KF-MyMap amc=KF-MyMap aws=1234567891
   (This will add just the map entry, the map in server cycle and workshop subscription.)

**-help** : Show this message

**-ig** : Ignore if the server is running (Not recommended)

**-info** : display application and server info

**-list** : list all installed items

**-redirect _<URL>_** : set custom redirect

**-redirect off** : disable custom redirect

**-remove _<WorkshopID>_ ** : Fully remove item

**-report ** : report all items installed without formatting

**-update _<WorkshopID>_** : Update an item from workshop)

** -validate** : Redownload all subscribed workshop files

**-webadmin on** : enable webadmin

**-webadmin off** : disable webadmin

**-webadmin port _<NUMBER>_ ** : set webadmin port (default 8080)

**-workshop on** : enable workshop redirect

**-workshop off** : disable workshop redirect

**-installserver _<PATH>_** : install a new server the follwing path
    (if a path is not specified the program will use the current directory)