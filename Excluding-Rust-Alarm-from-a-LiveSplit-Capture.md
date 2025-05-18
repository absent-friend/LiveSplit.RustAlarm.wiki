Rust Alarm takes up a variable amount of vertical space on your LiveSplit window. This can be a problem for recording layouts, where it's preferable to have fixed areas for each element of the recording. While it's unlikely that you'll have more than a couple flagged segments at any given time, you might not want to leave extra room in your layout for it. Here are some suggestions for capturing LiveSplit with Rust Alarm in the picture.

## Advanced Mask (requires an OBS plugin)

This is what I do, and in my mind it's the least hacky, most general solution. However, it requires the [Advanced Masks OBS plugin](https://obsproject.com/forum/resources/advanced-masks.1856/). If don't want to install a plugin (or you're not using OBS), skip ahead to the next sections.

Advanced Masks includes a "Shape" mask type that you can use to show a fixed portion of the LiveSplit window. Here are the steps:
* Add Rust Alarm to your layout. You should put it at the bottom of the window, below all of your other components.
> [!TIP]
> If you want to make the next steps a little easier, you can give Rust Alarm a different background color than the rest of your splits. Then you'll know exactly where to cut off the window.
* Take a screenshot of your LiveSplit window and save it to a file.
> [!TIP]
> On Windows, you can use `Win+Shift+S`, select the "Window Snip" option, and then click on the LiveSplit window.
* Open the screenshot in an image editor like Photoshop, GIMP, or MS Paint.
* Select the area of LiveSplit that you want to display. Take note of the width and height of the selection (in pixels).
* In OBS, add an Advanced Mask effect filter to your LiveSplit source:

![image](https://github.com/user-attachments/assets/05549ab8-6e5e-4b85-8091-94316a262349)

* Select `Alpha Mask` for the mask effect, `Shape` for the mask type, and `Rectangle` for the shape.
* Plug the width and height that you figured out earlier into their respective mask settings.
* Divide the width and height by two to get the Center X and Center Y, respectively, and plug those into the mask settings.

![image](https://github.com/user-attachments/assets/bcc6c75e-a0c7-404f-8c03-d5ff126fbe2f)

At this point, you should no longer see Rust Alarm in the capture. If you add more components that you don't want to display, you can put them at the bottom beneath Rust Alarm (or above it, so long as it's below the last component that you want to show). You shouldn't have to touch the mask again unless you change the part of the layout that you want to be visible.

## Hide it with another source

This option works well if your recording layout has a simple background, like a flat color. Just put LiveSplit on top of your main background, and then add another color source and use it to cover the portion of the window that you want to hide.

If your background is an image, you'll have to make a copy of the portion of the image that your LiveSplit window sits on top of, crop it to the part that you want to cover, and then put that copy on top. It may be difficult to match these up correctly, depending on how the background image is fit into the layout.

## Put LiveSplit at the very bottom of the recording layout

This limits your layout possibilities a bit, so I recommend trying the other options first. If everything else doesn't work, you can put your LiveSplit source at the bottom of the layout and have the part that you want to hide sit past the bottom edge.