This page will guide you through configuring Rust Alarm to suit your needs as a runner.

The sections within the settings tab are organized top to bottom from most to least important. We'll proceed in that order, starting with the Segments section.

## Segments
![segment-settings](https://github.com/user-attachments/assets/a19cd622-2941-490e-9812-8173f4c6daee)

The idea of this component is to warn you when a segment might be getting rusty. It does this by tracking streaks of "failures" — meaning resets, or splits that lose more than a specified amount of time. The grid at the start of the Segments section lets you define what "rusty" is for each segment in the run. Here's the breakdown for each column:

| Column | Description | Constraints |
| :----- | :---------- | :---------- |
| **Segment** | The name of the segment. | N/A |
| **Fail %** | The likelihood of a failure in this segment. When you fill this column out, it will fill out the next two columns with suggested values. | blank, or a number greater than 0 and less than 100. |
| **Warning #** | The number of back-to-back failures before this segment reaches the "Warning" level. This is when the component will display the segment in the Rusty Segments area of your splits. When you see this, you should focus a little harder on this part during your next attempt. | whole number greater than or equal to 1. |
| **Danger #** | The number of back-to-back failures before this segment raches the "Danger" level. At this point, you should probably stop and practice the segment until you feel confident. | whole number greater than Warning #. |
| **Max Time Loss** | The maximum amount of time that you're willing to lose to your best segment. If you fill this out, splits that lose more than the specified amount will be counted as failures. Leaving it blank means that only resets count as failures. | blank, or a time value |

The "Fail %" column is optional, but I recommend filling it out — it will tailor the initial values for "Warning #" and "Danger #" to the difficulty of the segment. If you don't like the suggested values, you can tweak them manually afterwards.

You can estimate the failure rate by practicing each segment some number of times and counting the number of failed attempts. e.g. If you fail the segment 15 times in 50 attempts, use 30 as your Fail %, since 15 / 50 = 30%.

Below the grid are controls that you can use to override the font and text color for segments in the Rusty Segments area. Tick the checkboxes to enable these overrides.

## Rust Colors
![rust-color-settings](https://github.com/user-attachments/assets/4a2cb054-039a-400b-b5a4-682f63eadf88)

These colors are used to paint the boxes that are displayed next to segment names in the Rusty Segments area of your splits. As a segment goes from Warning to Danger, its color will gradually transition from the Warning color to the Danger color, like so:

![rust-color-transition](https://github.com/user-attachments/assets/f7cfce85-3407-409e-bfeb-90ab9f27c790)

## Heading
![heading-settings](https://github.com/user-attachments/assets/28eb9cac-0a66-4cd2-850c-35f6b0cb038d)

Here you can override the font and color for the text in the heading portion of the Rusty Segments area. "Title" refers to the "Rusty Segments" text on the left-hand side of the window, and "Count" refers to the count of rusty segments on the right-hand side. (The count is a dash (-) when it's zero.)

![title-count](https://github.com/user-attachments/assets/b8345929-8055-491c-88d1-b5de917d2484)

## Misc.
![background-color](https://github.com/user-attachments/assets/b023b573-a71a-4b61-b280-ac1126f841e8)

You can set the background color for the Rusty Segments area. It has the same options as the Text component does.

Here's a real tricked-out example:

![image](https://github.com/user-attachments/assets/fd1f8dd6-98c1-42ee-b47e-38eee0b16166)