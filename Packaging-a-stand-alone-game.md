This Page will explain how to package a stand-alone game to work with the bridge.

### Baking
In the Unreal Engine Editor:

File -> Package Project -> supported platforms

disable all platforms besides Linux

then:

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

### testing
You can test the baked game using the DroneSimLab framework using the px4_gazebo demo. for example, this is how I tested it (out2 is my baked game directory mentioned earlier):

```
cd demos/px4_gazebo
GAME_PATH=/project_files/testprj7_14_4/out2/LinuxNoEditor/ PACKED_NAME=testprj7_14_4 ./runtmux_game_docker.sh
```

### some issues with packing with Linux
1. I was getting this warning in the log file for some of my static meshes:
```
Warning: Adjacency information not built for static mesh with a material that requires it. Using default material instead.
```
To solve this issues for each static mesh I opened the blueprint of the relevant material and change in the material node from "flat tesselation" to "no tesselation"

2. after compiling in shipping mode getting:
```
chmod: cannot access 'Oceantest1/Binaries/Linux/Oceantest1': No such file or directory
```
solved it by creating a symbolic link:
```
cd Oceantest1/Binaries/Linux/
ln -s Oceantest1-Linux-Shipping Oceantest1
```
```
