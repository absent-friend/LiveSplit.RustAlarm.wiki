This page will guide you through the configuration of Rust Alarm. If you have questions about anything, feel free to open an issue on GitHub or shoot me a message on Discord @ `absentfriend.` (period included)

The sections within the settings tab are organized top to bottom from most to least important. We'll proceed in that order, starting with the Segments section.

## Segments
![image](https://github.com/user-attachments/assets/9245751a-8083-4a11-a01f-e4d21f66237c)

The idea of this component is to warn you when a segment might be getting rusty. It tracks streaks of failures — meaning resets, or splits that lose more than a specified amount of time. The grid at the start of the Segments section lets you define what "rusty" is for each segment. Here's the breakdown for each column:

| Column Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description | Constraints |
| :----- | :---------- | :---------- |
| `Segment` | The name of the segment. | N/A |
| `Fail %` | The likelihood of a failure in this segment. When you fill this column, it will populate the next two columns with suggested values. | Blank, or a number greater than 0 and less than 100 |
| `Warning #` | The number of back-to-back failures before this segment reaches the `Warning` level. When a failure streak crosses this threshold, the segment will be flagged in the "Rusty Segments" area. You should focus a little harder on this segment when it reaches this level. | Whole number greater than or equal to 1 |
| `Danger #` | The number of back-to-back failures before this segment reaches the `Danger` level. At this point, you should probably stop and practice the segment until you feel confident. | Whole number greater than `Warning #` |
| `Max Time Loss` | The maximum amount of time that you're willing to lose to your best segment. If you fill this column, splits that lose more than the specified amount will be counted as failures. Leaving it blank means that only resets count as failures. | Blank, or a time value |

The `Fail %` column is optional, but I recommend filling it out — it will tailor the initial values for `Warning #` and `Danger #` to the difficulty of the segment. If you don't like the suggested values, you can tweak them manually afterwards.

You can estimate the failure rate by practicing each segment a number of times and counting the number of failed attempts. e.g. If you fail the segment 15 times in 50 attempts, use 30 as your `Fail %`, since 15 / 50 = 0.3 (30%).

Below the grid are controls that you can use to override the font and text color for segments in the Rusty Segments area. Tick the checkboxes to enable these overrides.

## Rust Colors
![rust-color-settings](https://github.com/user-attachments/assets/4a2cb054-039a-400b-b5a4-682f63eadf88)

These colors are used to paint the boxes that are displayed next to segment names in the Rusty Segments area of your splits. As a segment goes from `Warning` to `Danger`, its color will gradually transition between the corresponding colors, like so:

![rust-color-transition](https://github.com/user-attachments/assets/f7cfce85-3407-409e-bfeb-90ab9f27c790)

## Heading
![image](https://github.com/user-attachments/assets/a7f7b372-72f8-4384-911e-90456e4cf8c3)

Here you can override the font and color for the text in the heading portion of the Rusty Segments area. "Title" refers to the "Rusty Segments" text on the left-hand side of the window, and "Count" refers to the count of rusty segments on the right-hand side. (The count is a dash (-) when it's zero.)

## Misc.
![background-color](https://github.com/user-attachments/assets/b023b573-a71a-4b61-b280-ac1126f841e8)

You can set the background color for the Rusty Segments area. It has the same options as the Text component. The initial colors are completely transparent, so be sure to turn the Alpha slider up if you want to see your changes.

Here's a real tricked-out example:

![image](https://github.com/user-attachments/assets/fd1f8dd6-98c1-42ee-b47e-38eee0b16166)