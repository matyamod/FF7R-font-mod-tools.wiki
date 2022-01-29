In [chapter 1](https://github.com/matyalatte/FF7R-font-mod-tools/wiki/Font-Mod-Tutorial-Chapter-1-(Generating-.dds-and-.fnt)), you made bitmap textures (`.dds`) and a font descriptor file (`.fnt`).<br>
![tutorial2 3](https://user-images.githubusercontent.com/69258547/150639407-9cd383e7-00cf-48a5-a8be-d9521a31d42a.png)<br><br>

In this chapter, you will replace font assets with `.dds` and `.fnt`.<br>

## Requirements
- Fnt importer (included in [FF7R font mod tools](https://github.com/matyalatte/FF7R-font-mod-tools/releases))
- DDS replacer (included in [FF7R font mod tools](https://github.com/matyalatte/FF7R-font-mod-tools/releases))
- Unpacking tool (e.g. [QuickBMS](http://aluigi.altervista.org/quickbms.htm) and [the script](https://discord.com/channels/919508629646897234/919508630645137491/930559586048561153))
- Packing tool (e.g. [UnrealPak](https://discord.com/channels/919508629646897234/919508630645137491/923642487019561041))
- Text editor

If you can't access the links, you need to join [OpenFF7R](http://openff7r.com/) and get the Moral Support Role.

## 1. Unpack Resources
Unpack `pakchunk0_s22-WindowsNoEditor.pak`.<br>
In this tutorial, you will replace the following files.<br>

- `Menu\Billboard\Common\U_Com_JP_SystemFontNormal4K-01.uexp`
- `Menu\Resident\Font\JP\SystemFontNormalJP4K.uexp`
- `Menu\Resident\Font\JP\SystemFontNormalJP4K.uasset`

There are 3 texture assets (`*-00.uexp`, `*-01.uexp`, and `*-02.uexp`) for the Normal size font.<br>
So, you can replace `*-00.uexp` and `*-02.uexp` as well, but I recommend replacing `*-01.uexp` because it has only Chinese characters.<br>
<br>
\* If your display language is Chinese or Korean, replace `JP` with them (e.g. `U_Com_CN_SystemFontNormal4K-01.uexp`).<br>
\* If you want to mod other font sizes, replace `Normal` with `Small`, `Large`, or `XLarge` (e.g. `U_Com_JP_SystemFontLarge4K-01.uexp`).<br>
<br>

## 2. Replace bitmap textures
You will mod `U_Com_JP_SystemFontNormal4K-01.uexp` with `font_4Ktexture_replacer`.<br>
(I think other DDS replacers will work as well.)<br>

### 2.1. Edit `replace_texture.bat`
Open `font_4Ktexture_replacer\replace_texture.bat` with a text editor.<br>
Then, set these parameters.

- uexp: Where `U_Com_JP_SystemFontNormal4K-01.uexp` is.
- dds: The `.dds` file you made in chapter 1.
- new_uexp: Filename of a new uexp file.

![tutorial2_2_1](https://user-images.githubusercontent.com/69258547/150642638-eddf7f0a-a70d-4bbb-b81f-f1f137c6da22.png)<br>

### 2.2. Run `replace_texture.bat`
`font_4Ktexture_replacer\U_Com_JP_SystemFontNormal4K-01.uexp` will be generated.<br>
<br>
See [font_4Ktexture_replacer/readme.md](https://github.com/matyalatte/FF7R-font-mod-tools/blob/main/font_4Ktexture_replacer/readme.md) if you want to learn more about the texture replacer.<br>
<br>

## 3. Replace font descriptor
You will mod `SystemFontNormalJP4K.uexp` and `SystemFontNormalJP4K.uasset` with `fnt_importer`.<br>

### 3.1. Edit `import_fnt.bat`
Open `fnt_importer\replace_texture.bat` with a text editor.<br>
Then, set these parameters.

- uexp:Where `SystemFontNormalJP4K.uexp` is.
- fnt: The `.fnt` file you made in chapter 1.
- new_uexp: Filename of a new uexp file.
- first_page: This value will be added to all page ids in .fnt before importing them.

In this tutorial, you replaced page 1 (`*-01.uexp`).<br>
So, set 1 to `first_page` <br>

![tutorial2_2_2](https://user-images.githubusercontent.com/69258547/150643083-4bbe8408-dc4d-493e-8abb-d5c5e328eff0.png)

### 3.2. Run `import_fnt.bat`
New `SystemFontNormalJP4K.uexp` and `SystemFontNormalJP4K.uasset` will be generated in `fnt_importer`.<br>
<br>
See [fnt_importer/readme.md](https://github.com/matyalatte/FF7R-font-mod-tools/blob/main/fnt_importer/readme.md) if you want to learn more about the fnt importer.<br>
<br>

## 4. Make Mod Folder
Run `make_mod_folder.bat` (included in FF7R font mod tools).<br>
A mod folder (`test_mod`) will be generated.<br>

Place `U_Com_JP_SystemFontNormal4K-01.uexp` into
`test_mod\End\Content\GameContents\Menu\Billboard\Common`.<br>

Then, place `SystemFontNormalJP4K.uexp` and `SystemFontNormalJP4K.uasset` into `test_mod\End\Content\GameContents\Menu\Resident\Font\JP`.<br>
<br>

## 5. Pack Mod Folder
Pack `test_mod` with a packing tool.<br>
A mod file (`.pak`) will be generated.<br>
<br>

## 6. Done!
Place the `.pak` into the Paks folder and run the game!<br>
![tutorial](https://user-images.githubusercontent.com/69258547/150639496-3b040771-1cea-4f09-bb32-ab7a7e1063d0.png)<br>

## 7. Adjustment (Optional)
You can adjust the position of the characters by `slide_offset` and `widen_xadvance` in the fnt importer.<br>

e.g.<br>
slide_offset=\[20,40\]<br>
<img src = "https://raw.githubusercontent.com/matyalatte/FF7R-font-mod-tools/main/image/offset.jpg" width=392>
<br>

widen_xadvance=20<br>
<img src = "https://raw.githubusercontent.com/matyalatte/FF7R-font-mod-tools/main/image/xadvance.jpg" width=392>
<br>

