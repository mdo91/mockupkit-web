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

To create a magnified callout for an App Store screenshot, crop the detail from the same iPhone capture you place in the mockup. Import the crop as an image overlay in Mockup Kit and enlarge it beside the phone. Leave the original detail visible on the phone so readers can tell where the callout comes from.

## Crop a detail you can find on the full screen

Capture the app screen that shows the feature in use, with sample data you can publish. Keep the full capture and make a separate crop in an image editor. Include a label, row title or other detail that readers can match to the original screen. Check that the cropped text is sharp before importing it.

Imagine a transit app whose station details show “Oak Street” and a “Step-free entrance” label. Crop the station name and the entrance label from the same row. Keep both in the callout so a reader can match the enlarged label to Oak Street on the phone. Leave the departure times and nearby stations outside the crop so the entrance label has room to read.

## Place the crop beside the phone

1. In **Store Mockup**, import the full capture and choose your screenshot canvas. Position the phone so the station row stays visible and there is space for the crop. The [Mac screenshot guide](/blog/how-to-make-app-store-screenshots-on-mac/) covers canvas and device setup.
2. Open **Overlay**, choose **Add Images…**, and import the crop. Select its thumbnail and drag it beside the phone. Adjust **Scale** to make the label readable. Use **Horizontal** or **Vertical** to fine-tune its position.
3. Keep the callout close to the original row if the layout allows. Leave the station name and nearby controls visible inside the phone. For help moving an overlay or diagnosing clipping, see the [screenshot overlay guide](/blog/how-to-add-overlays-to-app-store-screenshots/).

![Mockup Kit screenshot composition with a phone, warm gradient and image overlays](/Assets/asset-2.png)

## Check that the callout and screen read together

View the board at a small browsing size. Read “Step-free entrance” in the callout, then find “Oak Street” on the phone. If the label is hard to read, trim unused space around the crop before increasing its scale. If the callout obscures the station row, move it. If the station name is still hard to locate, choose an app view where it is more prominent and make a new capture and crop.

Run screenshot preflight and resolve any overlay issues it reports. Export the selected board as an opaque PNG or JPEG and reopen it at full size to inspect the enlarged detail for blur and clipping. Confirm that the canvas dimensions fit the target display. [Apple screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications)

Keep the full capture, the separate crop and the final export outside Mockup Kit. The app keeps projects for the current session.
