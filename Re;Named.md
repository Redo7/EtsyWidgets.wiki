> [!IMPORTANT]
> The very first thing you should do after installing the widget is going into the `Image Assets` group and removing unwanted images.
This will hide the label from the widget. To bring it back simply re-upload the image.

### To assign a different label to a box, simply change it's `Event name:` value.
You can find all the possible values [in this list](https://gist.github.com/Redo7/f5cc1d36e0cb3d4143e20703492a2467). Do note that most of these only contain the amount, without the username.

#### By default, the widget is using the values from the `Simple Setup` group.
In order to change the behavior to use individual configurations, go to `Widget Setup` and change `Setup type:` from `Simple` to `Advanced`. After that each box can be customized to look different.

## Individual settings that may need explaining
### Box \# 
`Gap` - Only visible if `Text align:` is set to `Left / Center / Right`

`Box text overflow` - Should the text be visible outside the box (during animations)?

#### How does `Padding (Top/Right/Bottom/Left)` work
Ex. `0px 30px 0px 30px`

![](https://i.imgur.com/YOzrpFe.png)

Imagine an invisible border around the event box. Now assign the values in the order listed above to that border. So now the border is pushing the content inside of it; `0px` from `Top` and `Vottom` (text is vertically centered by default), and `30px` from the `Left` and `Right` side. If you change the `Right` value to `50px`, the border will shift the content on the right 50 pixels from it's edge.

### Amount Labels
if you wish to add a space before/after the amount for only one of the boxes, you need to add an invisible character [like this one](https://www.compart.com/en/unicode/U+2800) (this isn't a space)

## The rest of the settings should be self explanatory
