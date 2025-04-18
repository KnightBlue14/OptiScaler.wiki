## OptiFG (powered by FSR3 FG) + HUDfix (experimental HUD ghosting fix) 
* **OptiFG** was added with **v0.7**  
* **Only supported in DX12**  
* **Experimental way of adding FSR3-FG to games without native Frame Generation**, can also be used as a last case scenario if native FG is not working properly  
* Since FSR3-FG doesn't support HUD interpolation, it requires a HUDless resource to avoid HUD ghosting/garbling. In games without native FG, Optiscaler tries finding the HUDless resource when the user **enables HUDfix**.  
* Depending on how the game draws its UI/HUD, Optiscaler may or may not be successful in finding the HUDless resource.  

---

**0.** Before starting with OptiFG, please check the [OptiFG HUDfix incompatible games list](https://github.com/cdozdil/OptiScaler/wiki/Hudfix-incompatible) where OptiFG won't work properly without HUD ghosting.

**1.** To enable **OptiFG**, set `FGType=optifg` in `Optiscaler.ini`  
**2.** After selecting the desired upscaler in Opti Overlay, enable `FG Activate` and `FG Debug View` - should look like `this`


**3.** Now enable `FG HUD Fix` - All of the debug view fields need to be active now, but the main focus are the bottom 2 images. The goal is to find the appropriate **limit** where the bottom middle and bottom right images look completely same, BUT the bottom middle one must not have UI/HUD. Should be similar to `this`. Limit is usually in single digits (1-9). Unreal Engine games generally work the best with OptiFG.  
If there are missing fields, or the bottom 2 images are not the same, or the bottom middle has UI, OptiFG will not work properly - FSR-FG will either not work, or will duplicate frames.

**4.** If you've managed to correctly set up HUDfix, you can also try enabling `FG Async` for extra performance. Note - toggling `FG Async` while FG is active might cause crashes, in those cases try enabling it before enabling FG Active.

**5.** If HUD fix limit isn't able to find the correct images, you can try using `FG Immediate Capture` and `FG Extended` with Limit. Previous rule of Debug View Fields still stands.

**6.** FG Scale Depth to fix DLSS RR - specific setting for DLSS (4) games when using DLSS Ray Reconstruction along with OptiFG. New DLSS dlls (310+) have introduced some issues where OptiFG can't properly detect depth and interpolation doesn't work properly. Enable this option if the top middle field (green depth) is missing outlines and solid green.

---

### Examples of properly working HUDfix

* [Palworld](https://github.com/user-attachments/assets/d566e495-d761-492b-b80e-2a15745aab0e)  
* [HZD Remastered](https://github.com/user-attachments/assets/ac5d9700-6e84-4d4b-95c1-8b254a9d20a8) - HUDfix isn't even required as the game already provides a HUDless resource  
* [Midnight Suns](https://github.com/user-attachments/assets/d42249de-b5eb-40eb-9d36-8145e3e2f021)  
* [Path of Exile 2](https://github.com/user-attachments/assets/0ac48ff8-2547-4bc8-9dca-5d2ed89c0229)  
* [Thymesia](https://github.com/user-attachments/assets/7a46b879-8c03-4ac8-9b8e-c1ef074d68ee)  




### Examples of incorrect HUDfix values

* [AC Mirage](https://github.com/user-attachments/assets/ed6a603f-7727-4c75-8a1d-808b0fd2ab61) - HUDfix incompatible  
* [Dying Light 2](https://github.com/user-attachments/assets/fb502e30-b662-4f4c-afc2-d84819acea7d) - HUDfix incompatible  
* [FF14](https://github.com/user-attachments/assets/4c28df3a-ad9d-4c0e-978c-c84be5f81595)  
* [FF16](https://github.com/user-attachments/assets/c359059a-c1a6-4374-bd7f-62b52a3c40da)  
* [Misconfigured PoE2](https://github.com/user-attachments/assets/923f7190-f8d7-43c4-a15b-0c27b3ca7f9a)  


