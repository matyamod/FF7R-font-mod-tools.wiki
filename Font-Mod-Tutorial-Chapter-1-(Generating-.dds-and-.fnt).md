In this tutorial, you will replace Normal size font with [Bakso Sapi Font](https://www.dafont.com/bakso-sapi.font).<br>
(There are 4 font sizes in the game. Small, Normal, Large, and  XLarge.)<br>

![tutorial](https://user-images.githubusercontent.com/69258547/150639496-3b040771-1cea-4f09-bb32-ab7a7e1063d0.png)<br>


In this chapter, you will make bitmap textures (`.dds`) and a font descriptor file (`.fnt`)<br>
<br>
## Requirements
- [BMFont](https://www.angelcode.com/products/bmfont/): Generates bitmap textures (`.dds`) and a font descriptor file (`.fnt`) from a font file (`.ttf` or `.otf`).
- [NVIDIA Texture Tools](https://developer.nvidia.com/nvidia-texture-tools-exporter): Converts bitmap textures to BC5 format.
- font file (`.ttf` or `.otf`): In this tutorial, we will use [BaksoSapi.otf](https://www.dafont.com/bakso-sapi.font).
- `FF7R.bmfc` (included in [FF7R font mod tools](https://github.com/matyalatte/FF7R-font-mod-tools/releases))

## 1. Make Bitmaps and Font Descriptor
First of all, you need to make bitmaps and a font descriptor with BMFont.

### 1.1. Open BMFont

### 1.2. Load `FF7R.bmfc` (Options->Load configration)

### 1.3. Font Setting (Options->Font setting)
![tutorial1 2](https://user-images.githubusercontent.com/69258547/150637127-ac222c84-91b3-41f1-801a-0ebeec5f31b0.png)<br>
First, add `BaksoSapi.otf` from `Add font file` and select `Bakso Sapi` from `Font`.<br>
Then, input font size. I think 64 is good.<br>
Finally, input outline thickness.<br>
The outline thickness depends on the font size.<br>

| size | Small | Normal | Large | XLarge |
| --- | --- | --- | --- | --- |
| outline | 1 | 1 | 2 | 2 |

In this tutorial, you will replace Normal size font. So, input 1 to the outline thickness.<br>
<br>

### 1.4. Check Subsets
Check the subsets you want to export.<br>
I checked `Latin` and `Lation-1 Supplement`.<br>
<img src="https://user-images.githubusercontent.com/69258547/150637841-4a3bb8dd-26b8-4ef0-91d7-256dfee717db.png"><br>
### 1.5. Save Bitmap (Options->Save bitmap font as...)
Bitmap (.dds) and font descriptor (.fnt) will be generated.<br>
![tutorial1_5](https://user-images.githubusercontent.com/69258547/150637935-2d4bbe5e-915c-43f4-8eff-5c9dd0eb8a18.png)<br>


## 2. Convert Bitmaps to BC5
BMFont does not support BC5 format. So, you need to convert `.dds` with NVIDIA Texture Tools.

### 2.1. Open .dds with NVIDIA Texture Tools
<img src="https://user-images.githubusercontent.com/69258547/150638331-4f9c5b8e-ae74-4cbd-9201-ec3a7757f1cc.png" width=595><br>

### 2.2. Export as BC5 format
Select `BC5u RG 8bp | normal map` from `Format` and select `Color Map` from `Image Type`.<br>
Then, export it as `.dds`.<br>
![tutorial2 2](https://user-images.githubusercontent.com/69258547/150638333-8e049448-777b-4c91-9d81-202a2378bef7.png)<br>

### 2.3. Done!
If you open the new `.dds` image with NVIDIA Texture Tools, you will see yellow characters with green outlines and black back.<br>
![tutorial2 3](https://user-images.githubusercontent.com/69258547/150639407-9cd383e7-00cf-48a5-a8be-d9521a31d42a.png)<br>

<br>
<br>

[In the next chapter](https://github.com/matyalatte/FF7R-font-mod-tools/wiki/Font-Mod-Tutorial-Chapter-2-(Replacing-Font-Assets)), you will replace font assets with `.dds` and `.fnt`.
