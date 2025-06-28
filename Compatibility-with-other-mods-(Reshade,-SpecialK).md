If there is another mod (e.g. **Reshade** etc.) that uses the same filename (e.g. `dxgi.dll`), you can create a new folder called `plugins` and put other mod files in this folder. OptiScaler will check this folder and if it finds the same dll file (for example `dxgi.dll`), it will load this file instead of the original library.  
 
Another option for **Reshade** - rename Reshade dll to `ReShade64.dll`, put it next to Optiscaler and set `LoadReshade=true` in OptiScaler.ini  
 
![image](https://github.com/optiscaler/OptiScaler/assets/35529761/c4bf2a85-107b-49ac-b002-59d00fd06982)

## SpecialK

* **Option 1** - install OptiScaler as usual, then launch the game through SpecialK GUI (SKIF) 

---

* **Option 2** - using the Optiscaler `plugins` method above

Open SK GUI, click the `Config folder-Centralized` option (this will open the install folder), copy `SpecialK64.dll`, go to your game's folder where you installed Optiscaler, create a `plugins` folder, paste the SK DLL inside and rename it so Optiscaler and SK DLL have the **same name**.  

Screenshots below for illustration. 


![image copy](https://github.com/user-attachments/assets/b41b4743-079c-4f34-a3ea-cf11f4d332c9)
![image(2) copy](https://github.com/user-attachments/assets/4ca8e772-234f-4937-a37e-5288c0f89479)
