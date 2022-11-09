TODO: write this guide

For now, watch the (Outdated) Full Usage Demo:

[![Youtube Video](http://img.youtube.com/vi/He91J5tSwAQ/0.jpg)](https://youtu.be/He91J5tSwAQ "Full Workflow Guide for auto-sd-krita!")

## Inpainting

If coming from AUTOMATIC1111's webUI, you may be used to:

- Using white to color the inpainting mask.
- Using full resolution inpainting and mask blur.

However, auto-sd-paint-ext's inpainting is more sophisticated:

- The alpha/transparency channel is used for the inpainting mask (any color can be used).
- Use the selection area to select what region the model sees.
- The actual blur in the inpainting mask will be used as the mask blur.

**NOTE**: You have to create a paint layer to draw the inpainting mask & ensure the inpaint mask layer is selected.

Quick Jump:

- [How to perform Full Resolution Inpainting](#how-to-do-full-resolution-inpainting-in-krita)
- [How to perform Mask Blur](#how-to-do-mask-blur-in-krita)

### How to do Full Resolution Inpainting in Krita

In AUTOMATIC1111's webUI, usually the whole image is given to the Stable Diffusion model when inpainting an area. Turning on Full Resolution Inpainting causes the webUI to crop the image to only the region being inpainted plus some padding. This allows the model to inpaint at full resolution, before pasting the generated inpaint back into the original image.

In Krita, cropping the image given to the model is _more intuitive_, you just need to select the region you want the model to see.

![image](https://user-images.githubusercontent.com/42513874/200497039-b77fe3d0-defe-4710-8a0a-62c4c256d1ab.png)

This does the **exact same thing** as Full Resolution Inpainting, but with much more control over what the model sees.

### How to do Mask Blur in Krita

In AUTOMATIC1111's webUI, mask blur applies Gaussian blur to your inpaint mask before inpainting.

In Krita, you can also apply a Gaussian blur to your inpaint mask:

![image](https://user-images.githubusercontent.com/42513874/200498310-022d4f02-19f0-4cba-a0b6-4b09d29d1c50.png)

Or you may use a softer brush that has blur/fade effect (for example, airbrush) when drawing the inpaint mask: 

![image](https://user-images.githubusercontent.com/42513874/200497744-767311ab-b00e-432d-8da0-9e1a4fd6f4c0.png)
