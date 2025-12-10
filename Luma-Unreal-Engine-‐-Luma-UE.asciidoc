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
* *_Always check https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#unreal-engine[Luma UE] page if anything special is needed!_*

|**Notes**
a|
* *HOW TO GET OPTISCALER WORKING WITH LUMA*  
* Download **Luma UE** - https://github.com/Filoppi/Luma-Framework/wiki/Mods-List#unreal-engine[Luma Framework Unreal Engine]  
* Extract *Luma UE* and *OptiScaler files* to the game exe folder

---

* _ASI Loader methods are generally the most compatible, especially if you're using multiple mods_
* *Open Luma/Reshade overlay* with `Home` and set `Upscaler/Super Resolution` to *DLSS*

---

* *METHOD 1 - using Ultimate ASI Loader*
** Rename *Luma UE's* `dxgi.dll` to `*ReShade.asi*`
** Either install *OptiScaler* as `*OptiScaler.asi*` or manually rename `OptiScaler.dll` to `*OptiScaler.asi*`
** Download https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases[Ultimate ASI Loader x64], extract its `*dinput8.dll*` to game folder
** Rename UASI Loader's `dinput8.dll` to `**winmm.dll**`
** _https://github.com/user-attachments/assets/76a453a1-7c0e-4950-ada0-377d61fbdb6b[Folder structure] example_

---

* *METHOD 2*
** Keep *Luma UE's* default `dxgi.dll`
** Either install *OptiScaler* as `*winmm.dll*` or manually rename `OptiScaler.dll` to `*winmm.dll*` (might also work as `version.dll`)

---

* *METHOD 3 - loading Luma (ReShade) through OptiScaler*
** Useful if Method 1 crashes on e.g. non-Steam versions, or try using Win 10 + FSR4 + AgilitySDK Update
** Rename *Luma UE's* `dxgi.dll` to `*ReShade64.dll*`
** Either install *OptiScaler* as `*dxgi.dll*` or manually rename `OptiScaler.dll` to `*dxgi.dll*`
** In `OptiScaler.ini`, set `*LoadReshade=true*`
** _https://github.com/user-attachments/assets/7a9e1173-b769-4b99-9a36-787f8024a4d2[Folder structure] example_

|**Reported By**
|TheRazerMD, Bayu, san9
|=== 

