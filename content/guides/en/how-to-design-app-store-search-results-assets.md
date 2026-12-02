---
title: "How to design App Store Search Results assets"
description: "Design App Store Search Results artwork with a practical workflow for visual hierarchy, safe areas, small-size readability, and localized variants."
slug: "how-to-design-app-store-search-results-assets"
locale: "en"
publishedAt: "2026-12-02"
updatedAt: "2026-12-02"
primaryQuery: "how to design app store search results assets"
translationKey: "design-app-store-search-results-assets"
status: "published"
topics:
  - "headers-search-assets"
related:
  - "how-to-create-app-store-search-results-creative-asset"
  - "choose-universal-or-separate-app-store-creative-assets"
sources:
  - title: "Apple App Store asset best practices"
    url: "https://developer.apple.com/app-store/asset-best-practices/"
  - title: "Apple creative asset specifications"
    url: "https://developer.apple.com/help/app-store-connect/reference/app-information/creative-assets-specifications"
  - title: "Manage and preview assets in App Store Connect"
    url: "https://developer.apple.com/help/app-store-connect/manage-app-information/manage-your-app-store-assets"
---

Design an App Store Search Results asset around a task people can recognize: choose one main subject, add a visual clue that explains its purpose, and keep both readable inside the placement's safe area. Review the composition beside your app icon, name, and subtitle before committing to a layout.

This guide covers the optional Search Results creative image for eligible iOS and iPadOS 27+ listings, separate from screenshots and Apple Ads creative. For editor setup and export steps, follow the [Search Results asset tutorial](/blog/how-to-create-app-store-search-results-creative-asset/).

## Start with a visual brief

Write three lines before opening a template: who the image is for, which task the app helps them complete, and what the artwork should show beyond the subtitle. Use a real capability as the starting point.

For a fictional meal-planning app, the brief might be: “Busy home cooks; plan weekday dinners; show a meal assigned to a day.” A food photograph alone could suggest a recipe browser or restaurant app. Adding a recognizable planning cue makes the intended task more specific.

## Compare two compositions

Sketch one version with a meal card and a day marker, and another with a full week, shopping list, nutrition chart, and several meals. Reduce both until they resemble a small search listing. Ask someone who has not seen the brief what each image communicates.

If the second version becomes a collection of tiny boxes, remove secondary features. In the first version, keep the meal prominent while making the day marker large enough to establish the planning idea. This is a design exercise, not evidence of a conversion improvement.

## Protect the details that carry meaning

Apple's dedicated Search Results image uses a 3:2 canvas, from 1920 × 1280 to 3840 × 2560 pixels, in opaque PNG or JPEG. At the maximum size, the art-safe rectangle is 2168 × 1030 pixels at x = 836, y = 765. [Check Apple's current specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/creative-assets-specifications) and use the template for your chosen placement.

![Meal card and day marker inside the Search Results safe area, with decorative background outside the dashed boundary](/Assets/search-results-design-safe-area.svg)

The diagram illustrates a composition, not an Apple interface or upload-ready asset. In this example, both the meal and its day marker carry meaning, so both sit inside the dashed guide. Background shapes can extend beyond it. If the day marker only fits by shrinking everything, simplify the card or remove decorative layers.

A Universal image has a different canvas and safe area. Use the [Universal versus separate assets guide](/blog/choose-universal-or-separate-app-store-creative-assets/) before reusing the composition for a Header.

## Review readability and listing context

In Mockup Kit on Mac, arrange the concept in Headers & Search Results and inspect its illustrative Store Preview. Review it with your intended icon, name, and subtitle. Then inspect the artwork alone: can you identify the main subject without reading a headline?

Check a reduced-size export and a grayscale copy. If the day marker disappears against the meal card, increase separation through size, spacing, or lightness. If a long headline competes with the food, shorten it or let the subtitle supply that information. These are practical review methods, not Apple-mandated size or contrast thresholds.

Apple recommends purposeful, brief localized text and clear focal artwork. Its guidance also excludes specific prices, discounts, URLs, and unsupported claims. [Review Apple's asset best practices](https://developer.apple.com/app-store/asset-best-practices/) before approving the copy.

## Hand off a reviewed variant

- Confirm that the artwork depicts functionality the app actually offers.
- Check every locale with its own text and imagery; allow room for longer labels.
- Verify that essential details survive the relevant crop guides and remain recognizable at small sizes.
- Reopen the exported file to confirm its dimensions, opaque output, and intended content.
- Name the file clearly, such as `meal-plan-search-en-v01.png`, and record which concept and locale it contains.

Retain source artwork and exports before quitting Mockup Kit; projects are session-only. Its preview and preflight are aids. Use [App Store Connect's Preview tool](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-your-app-store-assets) to inspect supported devices, orientations, and languages, then submit the asset for Apple's review.
