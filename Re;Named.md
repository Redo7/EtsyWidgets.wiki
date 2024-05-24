>[!IMPORTANT]
>It's recommended to install the widget using the [widget.io](https://chromewebstore.google.com/detail/widgetio/fcgbjpajcfjnjgfdeookpnoefgcliljj) extension. For detailed installation process, read [Easy](https://gist.github.com/Redo7/5e5d9525adad476f6ab0f3f4262f112e) or [Manual](https://gist.github.com/Redo7/dc4b003710fc05655b14dd5ca257df32) setup.

# Re;Named Quickstart Guide

### 1. Upload the images
The very first thing you should do after installing the widget is going into the `Image Assets` group and uploading/unloading your images. This will show/hide the boxes. 

### 2. Assign label types
Each of the `Box #` inputs takes the image from its respective `Box # image` input.
Go into the desired `Box #` group and assign it's `Event name:` value. You can find all the possible options [in this list](https://gist.github.com/Redo7/f5cc1d36e0cb3d4143e20703492a2467). Do note that most of these only contain the amount, without the username.

### 3. Decide which setup type to use
Go to the `Widget Setup` group, and change the `Setup type:` to one of the two options.
`Simple` - Uses settings from the `Simple Setup` group for every box.
`Advanced` - Uses settings from the respective `Box #` group for every box.

### 4. Configure the widget to fit your needs

## Individual settings that may need explaining
### Box \# 
`Gap` - Only visible if `Text align:` is set to `Left / Center / Right`

`Box text overflow` - Should the text be visible outside the box (during animations)?

#### How does `Padding (Top/Right/Bottom/Left)` work
Ex. `0px 30px 0px 30px`

![](https://i.imgur.com/YOzrpFe.png)

Imagine an invisible border around the event box. Now assign the values in the order listed above to that border. So now the border is pushing the content inside of it; `0px` from `Top` and `Bottom` (text is vertically centered by default), and `30px` from the `Left` and `Right` side. If you change the `Right` value to `50px`, the border will shift the content on the right 50 pixels from it's edge.

### Amount Labels
if you wish to add a space before/after the amount for only one of the boxes, you need to add an invisible character [like this one](https://www.compart.com/en/unicode/U+2800) (this isn't a space)

## The rest of the settings should be self explanatory