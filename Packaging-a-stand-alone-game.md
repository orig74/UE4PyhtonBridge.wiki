This Page will explain how to package a stand-alone game to work with the bridge.


In the Unreal Engine Editor:

File -> Package Project -> Linux
choose a directory or (probably what you want) create a new one.

Click Open

Sit back and relax, It's going to take some time


when it is finished you can create a "GameUserSettings.ini" in the:    
 <your stand-alone game path>/LinuxNoEditor/testprj7_14_4/Saved/Config/LinuxNoEditor/

it is useful if you want to define some user settings like resolution and full-screen mode this is how my file looks like:
```
[/Script/Engine.GameUserSettings]
bUseVSync=False
ResolutionSizeX=800
ResolutionSizeY=600
LastUserConfirmedResolutionSizeX=800
LastUserConfirmedResolutionSizeY=600
WindowPosX=-1
WindowPosY=-1
FullscreenMode=2
LastConfirmedFullscreenMode=2
PreferredFullscreenMode=2
Version=5
AudioQualityLevel=0
FrameRateLimit=0.000000
DesiredScreenWidth=800
bUseDesiredScreenHeight=True
DesiredScreenHeight=600
LastRecommendedScreenWidth=-1.000000
LastRecommendedScreenHeight=-1.000000
LastCPUBenchmarkResult=-1.000000
LastGPUBenchmarkResult=-1.000000
LastGPUBenchmarkMultiplier=1.000000
bUseDesktopResolutionForFullscreen=False
```


