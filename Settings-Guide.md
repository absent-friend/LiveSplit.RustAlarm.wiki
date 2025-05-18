This page will guide you through the configuration of Rust Alarm. If you have questions about anything, feel free to open an issue on GitHub or shoot me a message on Discord @ `absentfriend.` (period included)

The sections within the settings tab are organized top to bottom from most to least important. We'll proceed in that order, starting with the Segments section.

## Segments
![segment-settings](https://github.com/user-attachments/assets/5683b2a2-84bf-42e0-9f3b-dab3c9bc3466)

The purpose of this component is to warn you when a segment might be getting rusty. It tracks streaks of failures — meaning resets, or splits that lose more than a specified amount of time. There are two "levels" of rust:
* `Warning`: You should focus harder on this segment during your next few attempts.
* `Danger`: You should stop and practice this segment until you're feeling confident.

The grid at the top of the Segments section lets you specify how many failures you need to reach these levels, as well as (optionally) the amount of time you need to lose for a split to be deemed a failure.

| Column Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description | Constraints |
| :----- | :---------- | :---------- |
| `Segment` | The name of the segment. | N/A |
| `Fail %` | The likelihood of a failure in this segment. When you fill this column, it will populate the next two columns with suggested values. | `number > 0 and < 100`, or blank |
| `Warning #` | The number of back-to-back failures before this segment reaches the `Warning` level. | `number >= 1` |
| `Danger #` | The number of back-to-back failures before this segment reaches the `Danger` level. | `number > Warning #` |
| `Max Time Loss` | The maximum amount of time that you're willing to lose to your best segment. Leaving this blank means that only resets count as failures. | Blank, or a time value: `[[hh:]mm:]ss[.sss]` |

The `Fail %` column is optional, but I recommend filling it out — it will tailor the initial values for `Warning #` and `Danger #` to the difficulty of the segment. If you don't like the suggested values, you can tweak them manually afterwards.

You can estimate the likelihood of failure by practicing each segment a number of times and counting the number of failed attempts. For example: If you fail the segment 15 times in 50 attempts, use 30 as your `Fail %`, since 15 / 50 = 0.3 (30%).

Below the grid are controls that you can use to override the font and text color for segments in the Rusty Segments area. Tick the checkboxes to enable these overrides.

## Rust Colors
![rust-color-settings](https://github.com/user-attachments/assets/4a2cb054-039a-400b-b5a4-682f63eadf88)

When a segment is flagged as rusty, a colored box is shown next to the segment name in the Rusty Segments area to signify the level of rust. As a segment goes from `Warning` to `Danger`, it'll transition gradually between the corresponding colors, like so:

![rust-color-transition](https://github.com/user-attachments/assets/f7cfce85-3407-409e-bfeb-90ab9f27c790)

You can customize these colors here. This is mainly useful when the default colors are hard to see against the background color.

## Heading
![image](https://github.com/user-attachments/assets/a7f7b372-72f8-4384-911e-90456e4cf8c3)

Here you can override the font and color for the text in the heading portion of the Rusty Segments area. "Title" refers to the "Rusty Segments" text on the left-hand side of the window, and "Count" refers to the count of rusty segments on the right-hand side.

## Misc.
![background-color](https://github.com/user-attachments/assets/b023b573-a71a-4b61-b280-ac1126f841e8)

You can set the background color for the Rusty Segments area. It has the same options as the Text component. The initial colors are completely transparent, so be sure to turn the Alpha slider up if you want to see your changes.

Here's a real tricked-out example:

![image](https://github.com/user-attachments/assets/fd1f8dd6-98c1-42ee-b47e-38eee0b16166)