# Object Detection Data Synthesis

Basic Data Synthesis pipeline to generate data for object detection tasks

## Updated

- Using ```cv2.findContours``` to identify the object's bounding box before pasting into backgrounds, which avoids not fitting between object and its bounding box.
- Fixing the overlap between the last object and the other one.

## How to run

### Run with command line

``` bash
python synthesis.py --backgrounds ./backgrounds \
                    --objects ./objects \
                    --savename ./synthesis \
                    --number 1000 \
                    --class_mapping ./class_mapping.json \
                    --class_txt ./classes.txt
```

## Sample

- Background images are contained in ```backgrounds``` folder

```
├── backgrounds/
    ├── background-0.jpg
    ├── background-1.jpg
    └── ...
```

- ```objects``` folder contain object images in subfolders (the best is `.png` format with `A` channel but any format is still runnable)

```
├── objects/
    ├── class_1/
    │   ├── image-0.png
    │   ├── image-1.png
    │   └── ...
    ├── class_2/
    └── ...
```
- Each image in ```objects``` folder will be pasted into background `n` times.

- Output is a synthesis folder containing `images` and `labels` dir same as YOLO format

- Sample visualization:

| Background | Object | Synthesis |
| :---: | :---: | :---: |
| ![](./sample/backgrounds/background-0.jpg) | ![](./sample/objects/vanamo/vanamo-0.png) | ![](./sample/synthesis/images/4b09b7ae-3290-45d7-afef-82a7c5cef26d.jpg) |

## Support synthesis methods

- Random Resize
- Random Rotate
- Random Transparency
- Random Perspective Transform
- Seamless Clone
- Grayscale

## Reference

This project is based on [github](https://github.com/PD-Mera/object-detection-data-synthesis). 