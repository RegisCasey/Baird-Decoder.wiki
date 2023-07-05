Introduced in version 1 is a section that allows you to add some "image processing" to the image *while* or *before* it is drawn out.
This section, dubbed **CUSTOMIZATION AND IMAGE PROCESSING** currently has two main settings to alter the appearance of the resulting image.

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/785f06a4-e140-4b74-b79c-8de786cc92fe)

# TintTone
The **TintTone** property is a tuple that makes up an RGB value. The RGB tuple is then added to the pixels while it is being drawn as a digital image, affecting the final image's color or brightness.

*By default, this value is set to `(0, 0, 0)`.*

By changing the RGB values in the `TintTone` tuple, you can manipulate the color tint or color tone of the resulting image.
Setting negative values tints the image, setting positive values tones the image.

*Tinting (left) colors the white areas, toning (right) colors the dark areas.*

![0-Toned-image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/a7d249bc-d6aa-49e8-b08b-dd44fa0007dc)
![0-Tinted-Image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/7cee4c74-c749-401c-beb3-a821aaf022b7)

By setting all three values in the `TintTone` tuple to the same value, you effectively control the image brightness. (An example being (32, 32, 32) or (-56, -56, -56).)

*Here, we have two images; one with all values set to 128, and the other with all values set to -128.*

![0-plus128](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/c8359b3d-8ebd-468e-af42-8e7698df8b75) 
![0-minus128](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/15664119-e7bc-4a87-92de-88cd5d888668)

# Levels

The **Levels** properties allows the user to adjust the tonal range of the image, albeit not as well as say, with a dedicated photo editor.

To make use of this property, `Levels` must be set to `True`. This will then enable an operation in the script to modify each pixel value based on whatever adjustments you told the script to make. To get this to work, the program has to essentially 'rewrite' the entire pixel value list for the image, but with the modifications. This adds another layer of processing for the program to do, and may increase the total processing time converting the text/audio file into a .bmp image. __If you are converting a long audio clip with many frames, or an image with many samples, it's recommended to leave this setting to `False` to avoid reducing processing speed.__

## Tone adjustment
There are three values that can be modified: **Highlights**, **Midtones**, and **Shadows**.
- **Highlights** modify values above RGB 170
- **Midtones** modify values between RGB 86 and RGB 169
- **Shadows** modify values below RGB 85

Each value can be assigned a negative or positive number - Negative numbers suppress the tones in that range, positive numbers bring them out.
To demonstrate this, the left image had a highlight boost of 50, the middle had a midtone boost of 50, and the right image had a shadow boost of 50.

![1-high50](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/72401d26-a9a4-441f-bcca-ccf98b2470d3)
![1-mid50](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/bb6ea901-8416-4439-a87a-7fd20eef5f2d)
![1-shad50](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/b0511bfb-689a-40ed-bace-8f88d919e42c)

Be advised that there is no histogram, and clipping is very much possible.
It's only advised to use this in case a correction must be made to the image due to a flaw in the original sample.

# INTERNAL PICTURE CONTROL
**It is not advised to modify these values. Do not report bugs if you modify these values.**

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/f9cc6f53-5e94-4932-a74b-fb355c2c587c)

In the script, you are going to look for `def generateFramePalette(dump):`. In the `for val in dump:` loop, you will find two
lines that can be modified to adjust how the program processes images.

- `val = val * -255` - This converts the audio value to an RGB value, but "-255" can be modified to adjust the image **contrast**.
-  `val = 255 - val - 164` - This inverts the image to a positive, but "164" can be modified to adjust the image **brightness**.

**There should be no reason for these values to be changed.** The script was calibrated to ensure the most accurate image reproduction
based on my testing, I'm only mentioning this for debugging purposes. Please use `TintTone` or `Levels` as it is a safer option.
