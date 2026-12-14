# 3D Objects Counter+

Count and measure connected objects.

[Run in Fiji](#run-in-fiji) | [Read and save results](#read-and-save-results) | [Worked example](#worked-example) | [Automation](#automation) | [Numerical results and CSV](Analysis.md)

## Install

In Fiji open **Help > Update... > Manage update sites**. Enable the site at `https://sites.imagej.net/3DObjectsCounterPlus/` or add it with **Add unlisted site**. Apply changes and restart Fiji. Check for **Analyze > 3D Objects Counter+**.

## Prepare your data

Open an 8-bit stack with bright foreground on a dark background. Set voxel spacing in Image > Properties.

### Practice images

To make three example stacks without downloading data, run the [practice macro](#create-practice-stacks). Count Practice signal with threshold 40 and permissive size limits. Expect four objects.

## Run in Fiji

1. Open **Analyze > 3D Objects Counter+**.
2. Adjust the threshold on the preview and set size limits to include the objects of interest.
3. Select Objects and the measurement table. Run and compare the numbers on the map with the rows.

## Settings

A threshold defines foreground. Size filters remove connected components. Redirect measures another aligned image while keeping these shapes.

## Read and save results

Objects shows full shapes. Centroids marks geometric centres. Centers of mass weights coordinates by intensity. Save the label map as TIFF to preserve numeric IDs. In a folder run, use batch_manifest.csv to check failures and batch_objects.csv for individual measurements.

## Worked example

Draw two separate filled white squares on black, away from the border. With threshold 128 and permissive filters expect two labels. Connecting them with a white line should produce one.

### Example output

Expect four objects with 192 voxels each. Raising the threshold to 125 keeps only the two brightest blocks.

| Volume (pixel^3) | Nb of obj. voxels | IntDen | Mean |
| --- | --- | --- | --- |
| 192 | 192 | 9600 | 50 |
| 192 | 192 | 19200 | 100 |
| 192 | 192 | 38400 | 200 |

[Reproduce this table with the practice script](Analysis.md#worked-example).

## Automation

[Run a self-contained Groovy example and export measurements](Analysis.md).

Open **Plugins > New > Macro** in Fiji. Activate the 8-bit stack before running. Paste the command and choose **Run**.

```java
run("3D Objects Counter+", "threshold=128");
```

### Create practice stacks

Open **Plugins > New > Macro** and run this block separately. It creates two label images and one raw signal. Use the window names in your analysis.

```java
// Run in Fiji with no project required. Creates three new images, leaving existing images alone.
newImage("Practice A", "16-bit black", 64, 64, 5);
a = getImageID();
newImage("Practice B", "16-bit black", 64, 64, 5);
b = getImageID();
newImage("Practice signal", "16-bit black", 64, 64, 5);
signal = getImageID();
for (z=2; z<=4; z++) {
    for (id=1; id<=4; id++) {
        x = 16 + 32*((id-1)%2);
        y = 16 + 32*floor((id-1)/2);
        selectImage(a);
        setSlice(z);
        square(x-4,y-4,id);
        selectImage(b);
        setSlice(z);
        square(x-2,y-4,id);
        selectImage(signal);
        setSlice(z);
        square(x-4,y-4,50*id);
    }
}
ids = newArray(a,b,signal);
for (i=0; i<ids.length; i++) {
    selectImage(ids[i]);
    setSlice(3);
    resetMinAndMax();
}
function square(left,top,value) {
    for (yy=top; yy<top+8; yy++)
        for (xx=left; xx<left+8; xx++)
            setPixel(xx,yy,value);
}
```

## Troubleshooting

If labels look identical, inspect pixel values. The solid display can hide different IDs.

## Command reference

- **Analyze > 3D Objects Counter+**
- **Analyze > 3D Objects Counter+ Batch...**
