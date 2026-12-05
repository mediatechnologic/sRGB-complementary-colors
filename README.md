# RGB-complementary-colors

## Short description: 
RGB complementary colors in RGB-Color-Wheel, CIE 1931 diagram and Oklch color space.
The interactive HTML file is for download and can be used locally without internet access.
A static screenshot of the interactive HTML tool is availabe in the PNG file.

## Long description:
A complementary color to a certain color #1 given with RGB coordinates (r, g, b) can be roughly estimated with (1-r, 1-g, 1-b). 
<br>This very rough and incorrect and visible as color #4 in the tool. 
<br><br>
However this is first of all not correct, because the gamma-curve coded sRGB coordinates have to be linearized before any addition. 
<br>Visible as color #5 in the tool.
<br><br>
And in addition the perceived lightness of the human eye is highly dependant on the color itself. 
<br>With this the complementary color can not be created by simple geometry methods in the color wheel or in the CIE 1931 diagram. 
<br><br>
A much better color space for this is Oklch (or historically Munsell, CIElab and others). 
<br>But this results in the fact, that not for all RGB colors a correct complementary color does exist.
<br><br>
That is why I created this html interactive page, which does show the borders of RGB color #1, where no complementary color does exist. 
<br>The hypothetical complementary color is color #2. This color #2 can be mapped to the visible gamut as color #3. 
<br>The correct linear and perceived additions of colors #1 plus color #2, #3, #4 and #5 is shown in the html tool. 
<br>Linear addition of color #1 and #5 will result in pure white. 
<br>Perceived addition of color #1 and #2 will result in pure gray value. 
<br>All other addtions will usuall not add ideally to white or gray and are just noted for reference. 
<br><br>
Note, that the CIE 1931 diagram is a little bit misused, because normally only fully saturated colors up to white are displayed in the RGB triangle. 
<br>Move the HSL slider and you see in all diagrams what happens to the border of out-of-gamut complementary colors. 
<br><br>
I hope this html tool is self explaining.
Thank you for any feedback.

Rudolf Eyberg (Last update: 2026-12-05)
<br>
<br>
<hr/>

Please see also the discussions and my contributions at pixls.us forum:
+ [https://discuss.pixls.us/t/color-harmony-with-srgb](https://discuss.pixls.us/t/color-harmony-with-srgb)
+ [https://discuss.pixls.us/t/color-harmony-with-ryb](https://discuss.pixls.us/t/color-harmony-with-ryb)

<br>

# History
| Date: | Version: | Comment: |
|:-------- |:--------:|:--------|
| ... | ... |
| 2026-12-05 | v19 | Added addition (perceived and linear) of color and complementaries. |
| 2026-12-04 | v14 | Optional "Adobe RGB 1998" color space |
| 2026-12-03 | v07 | First version v007 with "sRGB" color space |

<br>
<hr>
End of File