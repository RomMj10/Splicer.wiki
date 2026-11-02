<h1 align="center">Tutorial</h1>

## How it works?
Upload a valid file first. You may use two methods: Upload button at the right top corner OR simply drag the image. You can only import valid image files (PNG, JPEG, etc..)

<img alt="image" src="https://github.com/user-attachments/assets/16e7a762-b530-49b3-b94c-a35e4c5df766" />


You can also select several images and the tool automatically stitches them together

<img alt="image" src="https://github.com/user-attachments/assets/41913d52-d46f-40aa-a1f0-57cde00f4ce2" />

But the tool currently have 3 different flows depending on will you use.


>`Slice one image` - disables most settings for image stitching, This settings only allows you to slice images for a single atlas
>
>`Merge images` - disables slice settings and allows you to merge additional images for the current one
>
>`Merge and Slice` - enables all settings that allows you to merge multiple image and slice it

After uploading your image/s, you can adjust your cell slices on the left-side of the screen


<img alt="image" src="https://github.com/user-attachments/assets/deb0bb12-ebc0-4d49-8e52-dfd4c1ca7458" />


### Slice settings
The first setting you see from the sidebar is the slicing <b>Type</b>. There are currently `3` types of slicing methods for now.

`Grid by cell count` - Slices cell automatically based on number of columns and rows

`Grid by cell size` - Slices cells based on its size; You can adjust the cell size using the two fields, width and height. The size are measured on pixels

`Custom` - Slice a cell with your mouse; You can resize or delete the selected cell after slicing it

<hr>

`Offset X & Y` - Adjust your slice position; adding more X, goes right, while adding Y means the slices move down

`Padding` - Add border/space between your slices

`Name Prefix` - What name prefix would they add when slicing your images?; example: `block_texture_atlas` was named, then the slices will contain those along with their index number. Very neat when you have a certain naming convention in mind
<img alt="image" src="https://github.com/user-attachments/assets/225318e5-6b5c-4b14-a249-e68b2eb2dc7c" />

`Skip fully transparent cells` - looks for non-transparent pixels inside the cell. If there's none, skipped it!

`Anti-Aliasing lines` - [Optional] You may see blurry/smoothed grid lines if enabled

## Exporting
After uploading your image and successfully sliced all cells, you have option to export selected or all those slices bundled in Zip. You can also rename individual images before exporting them! You can also export it as a full spritesheet if you intend to combine separate images into a single atlas texture.

*Example: I want to export my block textures based on their names, you can do that by clicking their names on the field and edit the values*
<p align="center">
  <img  alt="image" src="https://github.com/user-attachments/assets/4c522cf3-2c1c-4a68-978f-9c96e403a36f" />
</p>


If you want your images to appear sharper, you may adjust the scale of the image using the scale option at the topbar. The scale ranges from 0.5x to 4x of its resolution. This setting is useful if you want to export those images and import to other platforms

<p align="center">
<img  alt="image" src="https://github.com/user-attachments/assets/99e0514f-57d0-49b0-9217-6c3d72025516" />
</p>

### Batch selection
To edit multiple files, first you need to select the first slice. Then hold shift and click another slice. The list will highlight multiple slices and this lets you delete them together or rename the selected batch. Use ctrl+click instead to select specific slices

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/77c765ee-3bd8-45f9-b78e-3c020aa7d362" />
</p>

Alternatively, you can select sliced cells at the canvas when you are having a hard time searching it inside the list

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/7ce54bd2-a870-44fd-be32-3ce69703fc69" />
</p>