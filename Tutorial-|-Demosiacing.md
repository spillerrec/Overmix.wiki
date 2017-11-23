This tutorial will cover the demosiac technique described at [spillerrec.dk - Removing mosaic censor](http://spillerrec.dk/2015/07/removing-mosaic-censor/)
Note that this was only a prof of concept, and you shouldn't expect this to 'just work'.

## Required software
- [Overmix](https://github.com/spillerrec/Overmix/releases), version 0.4.0 or newer
- [Gimp](https://www.gimp.org/downloads/)
- [G'MIC plugin for GIMP](http://gmic.eu/gimp.shtml)

## Finding a good slide
To get good results, your slide should:

- Contain movement in both vertical and horizontal directions
- Have saved every frame available
- Do not contain any animation in the censored area
- Be censored in the specific way mentioned in the blog post. There is no easy way to tell if this is the case sadly.

Since this can be difficult, here are some slides known to work to get a feel for it:

- Worksafe syntetic example used in this tutorial: [pixelated-kurisu.zip](https://mega.nz/#!txcGRRBa!y3YBc-Wq5oqN0i-iDP4WvF0EQyjtgnJMCRg9GQEaf_c)
- Real slide (NSFW), password is 'overmix': [TFS-ep1-slide.7z](https://mega.nz/#!hoMi2IgQ!kXp_ynYAbTTQBDGEi2FufoEJwEBbxcm45KckhzW_VTg)

## Detecting grid size
We need to find the size and offset of the mosaic. The easiest way to do this is to open one of the images in GIMP and fit a grid to match the mosaics:

1. Open one of the images in GIMP, like `00.png`.
1. Enable the grid: `View -> Show Grid`
2. Open the grid configuration:`Image -> Configure Grid...`
3. Adjust the `Spacing` and `Offset` until the grid matches up with the mosaics

You should have something like this:
![](images/demosaic-grid.png)
The grid size here is 11x11 with an offset of 0x0

For real slides this can be much more difficult, as compression artifacts makes the size inconsistent, and because it might not be a whole number and have different height/width. A tip is to scale the image by a factor of 10 to get a more precise size/offset.

## Render the normal averaged image
Drag and drop the `#align.xml.overmix` file into Overmix, click `Draw`, and save the resulting image as `average.png`. (Or load all the images and align them manually, but it is not as straightforward as it should for this image.)

## Creating a HR grid
Next we want to render the HR grid which avoids the blur. In Overmix select the `Average` render and use the `Skip` spinboxes for the mosaic size and `Offset` of the offset. Note that the offset should be added half the mosaic size (to use the center pixel) and currently `Skip` should be one lower than the real size (perhaps a bug).
![](images/demosaic-hr-correct.png)
Save the image as `hr.png`.

Try to mess around with them a bit to see if you got it right. Below is an example on the wrong mosaic size, notice how the censored area is very fuzzy:
![](images/demosaic-hr-incorrect.png)

Note that if the mosaic size is not a whole number you need to scale the input images such that you can use a whole `skip` size. You can use the `Scale` option in `Modify files` on the `Files` tab for that.

## Interpolate

Load the `hr.png` into GIMP and open the G'MIC plugin in `Filters -> G'MIC...`. Several filters are available, the one used here is called `Solidify` located in the `Repair` section. The `Edge-oriented` regularization seems to work the best.
![](images/demosaic-gmic.png)
Don't worry about the preview and click `Apply`. The resulting image will look something like this:
![](images/demosaic-interpolated.png)

## Merge
Since the current image is the result of how it would look like if the entire image had been censored, we want to use the parts of `average.png` everywhere else than the censored area.
Add `average.png` as a new layer (make sure it is centered properly on the decensored image) and use the rectangle tool to select the censored area.
![](images/demosaic-merge-select.png)
Remove the censored area by pressing `Delete` on your keyboard.
(Pro-tip: Blur your selection slightly to make the transition between the two images less obvious. Click the small rectangle below the vertical ruler to enter selection mask mode, and apply a bit of blur from the Filters menu, before exiting selection mask mode again and pressing `Delete`.)

The final image should look like this:
![](images/demosaic-result.png)