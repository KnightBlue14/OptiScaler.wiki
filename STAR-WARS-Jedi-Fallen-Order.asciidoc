[cols="1,1"]
|===
|**Version**
|0.9-pre6

|**Filename**
| _Check below for methods_

|**OS**
|Win 11 24H2

|**GPU**
|RX 9070XT

|**Inputs**
|DLSS with Luma Framework

|**Settings**
a|
* `Dxgi=false` if on AMD/Intel + `DontUseNTShared=true`

|**FG-Settings**
|N/A

|**Known Issues**
a|
-

|**Notes**
a|
* *HOW TO GET OPTISCALER WORKING WITH LUMA*  
* Download **Luma UE** - https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#unreal-engine[Luma Framework Unreal Engine]  
* Extract *Luma UE* and *OptiScaler files* to the game exe folder

---

* _ASI Loader methods are generally the most compatible, especially if you're using multiple mods_

---

* *METHOD 1 - using Ultimate ASI Loader*
** Rename *Luma UE's* `dxgi.dll` to `*ReShade.asi*`
** Either install *OptiScaler* as `*OptiScaler.asi*` or manually rename `OptiScaler.dll` to `*OptiScaler.asi*`
** Download https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases[Ultimate ASI Loader x64], extract its `*dinput8.dll*` to game folder
** Rename UASI Loader's `dinput8.dll` to `**d3d11.dll**`
** _https://github.com/user-attachments/assets/fdebf1dc-332b-422b-a8b8-2c30678278d7[Folder structure] example_

|**Reported By**
|TheRazerMD
|=== 

