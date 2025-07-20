> [!CAUTION]
> ***0a. Download the latest stable build of Optiscaler [from here](https://github.com/optiscaler/OptiScaler/releases/latest).***  
> 
> _We're also currently testing new prereleases before a new major version (**recommended** if **RDNA4** user)_ - [_**Nightly builds**_](https://github.com/optiscaler/OptiScaler/releases/tag/nightly)
> 
> ![image](https://github.com/user-attachments/assets/bdd6bc63-1729-4d53-872a-1ca482859a81)

> [!NOTE]
> _Since 0.7.7-Pre8, forced debugging is disabled. If you want to send a log file, set `LogLevel=0` and `LogToFile=true` and zip the log if it's too big._

## Automated

> [!TIP]
> **0b.** Please check the [**General Compatibility List**](https://github.com/optiscaler/OptiScaler/wiki/Compatibility-List) first for already documented fixes and workarounds - same for [**FSR4 Compatibility List**](https://github.com/optiscaler/OptiScaler/wiki/FSR4-Compatibility-List)

### **1.** Extract **all** of the Optiscaler files **by the main game exe**.  
> [!IMPORTANT]
> _(for _**Unreal Engine**_ games, look for the _**win_shipping.exe**_ in one of the subfolders, generally **`<path-to-game>\Game-or-Project-name\Binaries\Win64 or WinGDK\`**, **ignore** the `Engine` folder)_  
> 
> **Example paths** - _`Expedition 33\Sandfall\Binaries\Win64`_, `Jedi Survivor\SwGame\Binaries\Win64`, `Cyberpunk 2077\bin\x64`, `HITMAN 3\Retail`, `Warhammer 40,000 DARKTIDE\binaries`, `The Witcher 3\bin\x64_dx12`

### **2.** Run the `OptiScaler Setup.bat` script for automating the renaming process. BAT install should work for the vast majority of cases.  
> [!TIP]
> **2a.** For **AMD/Intel**, about using **DLSS Inputs** - it is necessary to select **Yes** if you intend to use Nukem mod, if you want Reflex->AL2 conversion (both require _**Fakenvapi**_), and especially if the game has only DLSS - _(this step is equivalent to Step 3 from Manual install for AMD/Intel)_

### **3.** If the batch file wasn't successful, please check the [Manual](Manual-Installation) steps.  
_For **AMD/Intel**, it usually fails at locating the `nvngx_dlss.dll` (devs put it in an unexpected place). In that case, it's enough to follow **Step 3** from Manual install._  

> [!TIP]
> If **AMD/Intel** and **DLSS inputs** aren't visible even after selecting **Yes** during Install, game requires adding [**Fakenvapi**](https://github.com/optiscaler/OptiScaler/wiki/Fakenvapi)

---

> [!CAUTION]
> ### If you need **Nukem** or **Fakenvapi**, now check their respective pages:
> * [**NukemFG mod**](https://github.com/optiscaler/OptiScaler/wiki/Nukem's-dlssg%E2%80%90to%E2%80%90fsr3)
> * [**Fakenvapi**](https://github.com/optiscaler/OptiScaler/wiki/Fakenvapi)

---

> [!NOTE]
> * Pressing **`Insert`** should open the Optiscaler **Overlay** in-game with all of the options (`ShortcutKey=` can be changed in the config file). 
> * Pressing **`Page Up`** shows the performance stats overlay in the top left, and can be cycled between different modes with **`Page Down`**.  
> * If Opti overlay is instantly disappearing after trying Insert a few times, maybe try **`Alt + Insert`** ([reported workaround](https://github.com/optiscaler/OptiScaler/issues/484) for alternate keyboard layouts).

For more info, please check [Readme - How it works?](https://github.com/optiscaler/OptiScaler?tab=readme-ov-file#how-it-works)  

---
> [!TIP]
> *[1] Linux users should add renamed dll to overrides:*
> ```
> WINEDLLOVERRIDES=dxgi=n,b %COMMAND% 
> ```

> [!IMPORTANT]
> **Please don't rename the ini file, it should stay as `OptiScaler.ini`**.

> [!NOTE]
> ### OptiScaler supports these filenames:
> * dxgi.dll 
> * winmm.dll
> * d3d12.dll _(from 0.7.7 nightlies)_  
> * dbghelp.dll _(from 0.7.7 nightlies)_  
> * version.dll
> * wininet.dll
> * winhttp.dll
> * OptiScaler.asi _(needs [Ultimate ASI Loader x64](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) or similar)_


---
> [!NOTE]
> ### _Example of correct AMD/Intel installation (with additional Fakenvapi and Nukem mod)_
> ![Installation](https://github.com/user-attachments/assets/977a2a68-d117-42ea-a928-78ec43eedd28)