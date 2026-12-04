# RGB-complementary-colors

## Short description: 
RGB complementary colors in RGB-Color-Wheel, CIE 1931 diagram and Oklch color space.
The interactive HTML file is for download and can be used locally without internet access.
A static screenshot of the interactive HTML tool is availabe in the PNG file.

## Long description:
A complementary color to a certain color given with RGB coordinates (r, g, b) can be roughly estimated with (1-r, 1-g, 1-b).<br>
However this is first of all not correct, because the gamma-curve coded sRGB coordinates first have to be linearized.<br>
And in addition the perceived lightness of the human eye is highly dependant on the color itself.<br>
With this the complementary color can not be created by simple geometry methods in the color wheel or in the CIE 1931 diagram.<br>

A much better color spaces for this is Oklch (or historically Munsell, CIElab and others).

But this results in the fact, that not for all RGB colors a correct complementary color does exist.<br>
That is why I created this html-coded page, which does show the borders of sRGB colors <br>
(where no complementary color does exist) in color wheel and in CIE 1931 diagram.<br>

Note, that the CIE 1931 diagram is a little bit misused, because normally only 
fully saturated colors up to white are displayed in the RGB triangle.
Move the HSL slider and you see in all diagrams what happens to the border 
of out-of-gamut complementary colors.
<br>
<br>
Please see also the discussions and my contributions at pixls.us forum:
+ [https://discuss.pixls.us/t/color-harmony-with-srgb](https://discuss.pixls.us/t/color-harmony-with-srgb)
+ [https://discuss.pixls.us/t/color-harmony-with-ryb](https://discuss.pixls.us/t/color-harmony-with-ryb)

I hope this html tool is self explaining.
Thank you for any feedback.

Rudolf Eyberg (Last update: 2026-12-04)
 <br>
 <br>

# History
| Date: | Comment: |
|:-------- |:--------|
| ... | ... |
| 2026-12-04 | Updated version v014 with optional "Adobe RGB 1998" color space |
| 2026-12-03 | First version v007 with "sRGB" color space |
 <br>
<br>
<hr/>
End of File