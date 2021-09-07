> **NOTE**: This page currently assumes you already know how to create a map and just want to _add it to the mod_.
>
> There is a short (increasingly out of date) tutorial available: https://www.youtube.com/watch?v=bx5BZwCA9WA.

> **NOTE**: Any model with a `.png` texture won't work for Grid Projection or other Projectors.
>
> How should you solve this in your maps?
> 1. Try using a `.jpg` texture instead (this will not support transparency, and might make your model look ugly if its not designed for this).
> 2. Create a Custom `AssetBundle` for your terrain feature instead:
> 
>     https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/.
>
> You can use a Standard Cutout Shader as your material, or write a custom shader that does not IgnoreProjectors.
>
> _Custom shaders require more GPU performance to draw, so don't make a map full of these things._

---

Once you've finished or updated a map and saved it to its cartridge, you can suggest it as a "featured map".

1. Right click your map cartridge, and click "Save Object":

![Save Object](https://user-images.githubusercontent.com/168174/101266426-98a03d80-3703-11eb-84b6-6d122c4b9b86.png)

2. Find your `Saved Objects` folder on your PC and **copy that path into your clipboard.** 

> For Windows users, this path is usually:
>
> ```
> C:\Users\YOURNAME\Documents\My Games\Tabletop Simulator\Saves\Saved Objects
> ```

3. Navigate to `Modding` > `Cloud Manager` in Tabletop Simulator

![Modding](https://user-images.githubusercontent.com/168174/101266471-f5035d00-3703-11eb-84f9-aead39bf9482.png)
![Cloud Manager Menu](https://user-images.githubusercontent.com/168174/101266476-00568880-3704-11eb-88b3-66def2ddf0a9.png)

4. Find a folder you'd like to store it in (or use the root folder), and click "Upload Local File":

![Upload Local File](https://user-images.githubusercontent.com/168174/101266495-1c5a2a00-3704-11eb-89ea-14039c3b48aa.png)

5. Paste your `Saved Objects` folder, find the object you saved, and upload it. Then copy the URL of the saved object:

![Saved Map](https://user-images.githubusercontent.com/168174/101266518-3eec4300-3704-11eb-92f6-ccbef6e899dd.png)

> For example, the URL will look something like:
> `http://cloud-3.steamusercontent.com/ugc/1646592601245347987/AC056D4619E1FD0C94DFDFC7602C5336BB1FCBD3/`

6. You can then [propose an edit to one of our categories of `maps.json` files][propose-edit]

> ```
>   {
>     "name": "Tatooine: \"Scum and Villainy\"",
>     "url": "http://cloud-3.steamusercontent.com/ugc/1646592601245347987/AC056D4619E1FD0C94DFDFC7602C5336BB1FCBD3/"
>   }
> ```

---

**Once we've accepted your change**, it will _automatically_ appear in the "Featured Maps" list in the mod without any other updates necessary.

[propose-edit]: https://github.com/swlegion/tts/blob/master/contrib/maps/competitive.json

### Custom texture maps

In the mod menu, navigate to Maps > Custom > Custom Texture to load up a custom texture map.

If you so choose, you can use any of the other prebuilt texture maps in there.

![](https://i.imgur.com/RgLnl3H.png)
You'll see a Luke Skywalker model on the bottom left of the map. Upload your custom texture battlefield image to any online image hosting website, then paste the image file (JPG) into the field. Press the change battlefield image button. Then right click Luke and change its tint to your desired base tint and press set base tint color. You can now delete the Luke Skywalker mini.

![](https://i.imgur.com/3TusJwj.png)
You can now start building your map. Simply grab the grey bag from the top right corner and use any of the terrain pieces in there. You can right click the terrain pieces to set custom descriptions for the terrain if you so desire. Lock all your terrain to keep them in place.

Once you're done simply save the map with the save map function the mod menu and a cartridge containing the map will appear in the map loader.

![Featured Maps](https://user-images.githubusercontent.com/168174/101266601-1a449b00-3705-11eb-8d33-ddc7b952dae3.png)