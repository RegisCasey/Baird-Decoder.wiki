This page covers two sections of the Baird Decoder script - **CONFIGURATIONS** and **IMAGE CALIBRATION**.

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/c7c95dd5-8054-40c4-b566-0bb42828a73d)

# Configurations
Basic configurations for configuring the input file prior to being processed by the Baird Decoder.

## Frame
All images have a resolution (unless it's physical, but that's not the point), and the Baird Decoder requires you to define the resolution of the image supposedly stored within that audio clip or text file dump.

How this program works is that the program draws the image vertically, from left-to-right, as shown here:

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/5cc92c11-d25f-4034-aed5-23dbf7b0fc5e)

Assuming your image audio is formatted in that way, you'll need to set the `Frame` tuple to the `(x,y)` resolution of your image; where `x` is your resolution in lines (i.e. a 32-line TV image), and `y` is the **height** of your image. **Please do keep in mind,** the `y` value is very touchy, as in, if the value is off, your image may return slanted/askewed, and the picture will roll.

If your image comes out slanted, try adjusting the `y` value until the slanting gets less severe. If the image starts slanting in the other direction (as shown here), head in the other direction by one pixel. If you can't seem to straighten out the image further, then see SlantCorrection.

![2-64x67](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/657e2f58-4828-46ba-8dfa-82b6db43eb36)
![2-SlantCorrect](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/c0122a79-bfd7-4dea-bcc4-21ba1cc969ea)
![2-64x69](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/2925737f-b7a5-43dd-8059-5618b00408b1)

Sidenote: Depending on the footage, it may help to *double* the x value, and play around with the y value, to avoid losing any potential resolution and detail.

## MultiFrame
Set the `MultiFrame` value to `True` if your audio file contains more than one image/frame, otherwise leave at `False`.

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/253421b3-e281-4eed-96b2-2895ec8a5ea2)


## FrameRate
*This value is only used if `MultiFrame` is set to `True`.*

By default, the `FrameRate` is set to 1, but if your audio clip contains multiple image frames within one second, then you'll need to set this value accordingly to account for that framerate. This setting is important as the value is needed for a resampling equation within the code. (In other words, the image wouldn't display at the correct size without this value)

# Image Calibration

## VerticalOffset
Shifts the image up or down to assist with framing an image.
This example image had its `VerticalOffset` set to `30`.

![2-vertplus30](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/ad38d016-2572-40da-a001-18d8711ad4fd)

## HorizontalOffset
Unknown, probably did something in v0.2, but now mimics `VerticalOffset`.

## SlantCorrection
Fixes slanting/askew image, leave `True` by default.
Set `SlantCorrection` to 'False' only if slanting is happening with 'True' and changing the vertical resolution doesn't fix it, or changing the vertical resolution is getting a non-slanted image, but rolling picture.

![2-SlantCorrectOff](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/557e2f91-7a5e-49c8-9ef2-038b9a3ead75)
![2-SlantCorrectOn](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/ae75b616-ca47-4749-82e5-6bfff21a5664)

