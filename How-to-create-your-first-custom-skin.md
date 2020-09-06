Tools used in this Tutorial:
* Photoshop (Gimp and Paint works too)
* Obsidian
* LCSManager
* [XnConvert](https://www.xnview.com/de/xnconvert/#downloads) (Best free image convertion tool)

I personally use the LCSManager by moonshadow565 to create my mods because we can edit the mods. So let's simply create a recolored custom skin.

1. First you need to extract the wad.client file and select the file you want to modify.
![](https://media.discordapp.net/attachments/703516038263865358/752189197846315107/unknown.png?width=908&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752189619839303730/unknown.png?width=892&height=512)
2. After that go to the image file you want to modify and import it into your image editor. For me it's Photoshop.
![](https://media.discordapp.net/attachments/703516038263865358/752189738688970773/unknown.png?width=928&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752190812938436658/unknown.png?width=1038&height=512)

What you also can do if you don't have any dds plugin installed is to convert your .dds file into .png using XnConvert.

![](https://media.discordapp.net/attachments/703516038263865358/752190000258482226/unknown.png?width=1053&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752190236813164564/unknown.png?width=1060&height=512)

3. Now we can repaint the textures.
![](https://media.discordapp.net/attachments/703516038263865358/752191384185733210/unknown.png?width=917&height=512)
4. If done we save it as .dds dxt1. DXT1 means we don't have a transparent channel. If you want to have a transparent texture choose DXT5.
Or Save it as .png and convert it with the XnConvert Tool to .dds

![](https://media.discordapp.net/attachments/703516038263865358/752191659122622525/unknown.png?width=739&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752192234496983100/unknown.png?width=754&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752192356362616952/unknown.png?width=1139&height=466)
![](https://media.discordapp.net/attachments/703516038263865358/752192539372683274/unknown.png?width=1066&height=512)

5. Now we need to add also 2x_ and 4x_. These textures are needed if someone is using the low resolutions for the character. XnConvert can do that easy by doing this:

![](https://media.discordapp.net/attachments/703516038263865358/752197298603294830/unknown.png?width=1060&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752197570201256067/unknown.png?width=1041&height=512)

6. Now we are ready to pack into a modfile. Go to LCSManager and click on create a mod. After that add your informations and add the RAW Folder

![](https://media.discordapp.net/attachments/703516038263865358/752192717660094522/unknown.png)
![](https://media.discordapp.net/attachments/703516038263865358/752193075584958594/unknown.png)

7. Never select the DATA, LEVELS or ASSETS Folder otherwise it will not work. Select the folder ABOVE theses folders.

![](https://media.discordapp.net/attachments/703516038263865358/752193466670252062/unknown.png?width=864&height=512)
![](https://media.discordapp.net/attachments/703516038263865358/752193748670087168/unknown.png)

8. Done! Now we can load it ingame 👍

![](https://media.discordapp.net/attachments/703516038263865358/752194621588897824/Desktop_Screenshot_2020.09.06_-_17.52.07.44.png?width=910&height=512)