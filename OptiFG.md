## OptiFG (powered by FSR3 FG) + HUDfix (experimental HUD ghosting fix) 
* **OptiFG** was added with **v0.7**  
* **Only supported in DX12**  
* **Experimental way of adding FSR3-FG to games without native Frame Generation**, can also be used as a last case scenario if native FG is not working properly  
* Since FSR3-FG doesn't support HUD interpolation, it requires a HUDless resource to avoid HUD ghosting/garbling. In games without native FG, Optiscaler tries finding the HUDless resource when the user **enables HUDfix**.  
* Depending on how the game draws its UI/HUD, Optiscaler may or may not be successful in finding the HUDless resource.  
---
* To enable **OptiFG**, set `FGType=optifg` in `Optiscaler.ini`
* After selecting the desired upscaler in Opti Overlay, enable `FG Activate` and `FG Debug View` - should look like this


* Now enable FG HUD Fix - All of the debug view fields need to be active now, but the main focus are the bottom 2 images. The goal is to find the appropriate limit where the bottom middle and bottom right fields look completely same, BUT the bottom middle one must not have UI/HUD. 