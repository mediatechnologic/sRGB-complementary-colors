# sRGB-complementary-colors
[
[!srgb-complementary-color_v007_v20261203.png](srgb-complementary-color_v007_v20261203.png)](https://github.com/mediatechnologic/sRGB-complementary-colors/blob/main/srgb-complementary-color_v007_v20261203.png)
github.com/mediatechnologic/sRGB-complementary-colors/blob/main/srgb-complementary-color_v007_v20261203.png

Short description: 
sRGB complementary colors in sRGB-Color-Wheel, CIE 1931 diagram and Oklch color space.

Long description:
A complementary color to a certain color given with sRGB coordinates (r, g, b) can be roughly estimated with (1-r, 1-g, 1-b).
However this is first of all not correct, because the gamma-curve coded sRGB coordinates first have to be linearized.
And in addition the perceived lightness of the human eye is highly dependant on the color itself.
With this the complementary color can not be created by simple geometry in the color wheel or in the CIE 1931 diagram.

A much better color spaces for this is Oklch (or historically Munsell, CIElab and others).

But this results in the fact, that not for all sRGB colors a correct complementary color does exist.
That is why I created this html-coded page, which does show the borders of sRGB colors 
(where no complementary color does exist) in color wheel and in CIE 1931 diagram.

Note, that the CIE 1931 diagram is a little bit misused, because normally only 
fully saturated colors up to white are displayed in the sRGB triangle.
Move the HSL slider and you see in all diagrams what happens to the border 
of out-of-gamut complementary colors.

The html file is for download and can be used locally without internet access.

I hope this html page is self eplaining.
Thank you for any feedback.

Rudolf Eyberg

Last update: 2026-12-03
