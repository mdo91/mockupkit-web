---
title: "How to create a magnified callout for an App Store screenshot"
description: "Make a small detail readable in an App Store screenshot by cropping it from the original app capture and placing the crop beside the phone in Mockup Kit."
slug: how-to-create-magnified-app-store-screenshot-callout
locale: en
publishedAt: "2026-11-29"
updatedAt: "2026-11-29"
primaryQuery: "app store screenshot magnified callout"
translationKey: magnified-app-store-screenshot-callout
status: published
topics:
  - screenshot-mockups
related:
  - how-to-add-overlays-to-app-store-screenshots
  - how-to-make-app-store-screenshots-on-mac
sources:
  - title: "Apple screenshot specifications"
    url: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications
---

To create a magnified callout for an App Store screenshot, crop the detail from the same iPhone capture you place in the mockup. Import the crop as an image layer in Mockup Kit and enlarge it beside the phone. Leave the original detail visible on the phone so readers can tell where the callout comes from.

## Crop a detail you can find on the full screen

Capture the app screen that shows the feature in use, with sample data you can publish. Keep the full capture and make a separate crop in an image editor. Include a label, row title or other detail that readers can match to the original screen. Check that the cropped text is sharp before importing it.

Imagine a transit app whose station details show “Oak Street” and a “Step-free entrance” label. Crop the station name and the entrance label from the same row. Keep both in the callout so a reader can match the enlarged label to Oak Street on the phone. Leave the departure times and nearby stations outside the crop so the entrance label has room to read.

## Place the crop beside the phone

These steps use the iPhone screenshot editor in Mockup Kit 2.7.0.

1. In **Store Mockup**, open **App Store Preview Size**. Set **iPhone Size** for your target display and click **Choose Screenshot…** to import the full capture. Move the phone to leave room beside it while keeping the station row visible. The [Mac screenshot guide](/blog/how-to-make-app-store-screenshots-on-mac/) covers canvas and device setup.
2. In **Layers**, choose **Add** → **Image…** and import the crop. Select the new image layer. Under **Selected Layer**, set **Content** to **Fit** so the whole crop stays visible.
3. Drag the crop beside the phone. Adjust **Width %** and **Height %** in **Selected Layer** until the label is readable, and use **X %** and **Y %** to fine-tune its position. Keep the callout near the original row while leaving the controls on the phone visible.

![The Oak Street station card is visible on the phone and enlarged beside it, with Step-free entrance readable in both.](/Assets/images/magnified-app-store-screenshot-callout.png)

## Check that the callout and screen read together

View the board at a small browsing size. Read “Step-free entrance” in the callout, then find “Oak Street” on the phone. If the label is hard to read, trim unused space around the crop before increasing its scale. If the callout obscures the station row, move it. If the station name is still hard to locate, choose an app view where it is more prominent and make a new capture and crop.

In **Export**, click **Export for App Store** for the selected board. If preflight reports a blocking issue, resolve it and export again. Save as PNG or JPEG, then reopen the export at full size to check the enlarged detail for blur and clipping. Confirm that the canvas dimensions fit the target display. [Apple screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications)

Keep the full capture, the separate crop and the final export outside Mockup Kit. The app keeps projects for the current session.
