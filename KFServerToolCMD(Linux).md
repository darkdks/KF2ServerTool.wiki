## Download
Go to <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/KF2ServerToolCMD">code/KF2ServerToolCMD</a> and download the file.

## Installation

- Put the KF2ServerToolCMD inside the server folder
- Launch it from terminal with -list argument (./KF2ServerToolCMD -list)
- A new file called KF2ServerToolCMD.ini will be created in the last step. Edit this file if you don't use the default paths of KFEngine and KFGame.
- Install steamcmd: "apt-get install steamcmd" or download it from <a href="https://github.com/darkdks/KF2ServerTool/blob/master/code/steamcmd/steamcmd_linux.tar.gz">here</a> and extract for a folder (eg KF2Server/steamcmd/) 
- Configure the KF2ServerToolCMD.ini to specify it ("steamcmd.sh" relative path, "steamcmd" for global installation or the any absolute path)
- K2ServerToolCMD -help to see all available commands

## Usage

  KF2ServerToolCMD -option <value>

`Example:`
`KF2ServerToolCMD -addmap 1234567891`

Options:
-addmap <WorkshopID>   : Download and add map to entries

-addmod <WorkshopID>   : Download and add mod to entries

-config <FileName.ini>  : Specify a custom  KF2ServerToolCMD.ini, if dont exists
    a new one will be created. Then the tool will work only with the configured KF2Game
    and KFEngine ini specified inside the custom KF2ServerToolCMD ini file.
    Also when this option is set the tool will ignore show items
    that the current config is not subscribed

-custom <Arguments>  : Does one o more specied steps
    Custom arguments:
    aws=<WorkshopID>  : Add specified Workshop subscribe
    rws=<WorkshopID>  : Remove specified Workshop subscribe
    ame=<MapFileName> : Add specified Map Entry
    rme=<MapFileName> : Remove specified Map Entry
    amc=<MapFileName> : Add specified Map In Map Cycle
    rmc=<MapFileName> : Remove specified Map In Map Cycle
    adl=<WorkshopID>  : Download specified Workshop map or item to cache
    rdl=<WorkshopID>  : Remove specified Workshop map or item to cache

    Example: KF2ServerToolCMD -custom ame=KF-MyMap amc=KF-MyMap aws=1234567891
   (This will add just the map entry, the map in server cycle and workshop subscription.)

-help : Show this message

-ig  : Ignore if the server is running (Not recommended)

-info : display application and server info

-list : list all installed items

-redirect <URL>: set custom redirect

-redirect off: disable custom redirect

-remove <WorkshopID>   : Fully remove item

-report : report all items installed without formatting

-update <WorkshopID>  : Update an item from workshop)

-validate  : Redownload all subscribed workshop files

-webadmin on: enable webadmin

-webadmin on: disable webadmin

-webadmin port <NUMBER>: set webadmin port (default 8080)

-workshop on : enable workshop redirect

-workshop off : disable workshop redirect

-installserver <PATH>: install a new server the follwing path
    (if a path is not specified the program will use the current directory)


→ E:\KF2_SERVER›