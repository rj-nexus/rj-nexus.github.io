# Marketing Post Generator

The Marketing Post Generator turns one of your posts into a ready-to-share social media graphic, without leaving the admin panel. You pick a post, adjust the design, and download the result as an image.

<p align="center">
  <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/main/assets/image/screenshot-26-11/marketin-sehifesi.png" alt="Marketing Post Generator" width="90%"/>
</p>

## Where to find it

Open **Posts** in the admin sidebar. Next to the button for creating a new post, there is a **Create Marketing Post** button. It opens the generator at `/admin/tools/marketing`.

## Quick start

1. Open **Posts** and click **Create Marketing Post**.
2. On the **Content** tab, search for a post and click it. Its title, excerpt and image fill the design automatically.
3. Choose a size above the preview, for example **1:1** for a square post or **9:16** for a story.
4. On the **Layout** tab, click one of the **Quick styles**, or pick a **Layout** yourself.
5. Adjust colors, text and effects on the other tabs. The preview updates instantly.
6. Click **Download PNG** (or JPG, WebP) at the top right.

Everything happens in your browser. The design is not uploaded or saved to the server.

## The header buttons

| Button | What it does |
|---|---|
| **Reset** | Returns the content and all design settings to their defaults. Saved templates are kept. |
| **Copy** | Copies the finished image to the clipboard as a PNG, so you can paste it directly into a chat or an editor. |
| **All sizes (ZIP)** | Renders the design in all five standard formats and downloads them in one ZIP file. |
| **Download** | Downloads the current design in the file type chosen on the **Export** tab. The file name is based on the title and the size, for example `my-title-1080x1080.png`. |

## Sizes

The buttons above the preview set the canvas size.

| Button | Size (px) | Typical use |
|---|---|---|
| **1:1** | 1080 × 1080 | Square feed posts |
| **4:5** | 1080 × 1350 | Portrait feed posts |
| **9:16** | 1080 × 1920 | Stories and vertical video covers |
| **16:9** | 1920 × 1080 | Wide posts, link previews |
| **4:3** | 1440 × 1080 | Classic landscape |
| **Custom** | Any size from 200 to 4000 px per side | Anything else |

The **Guides** checkbox draws a dashed safe margin on the preview. In the 9:16 format it also marks a top and a bottom zone in red. Keep important text out of those zones, because the app's own interface often covers them. Guides appear only on screen and are never included in the exported image.

## The tabs

### Content

- **Pick a post:** search your posts by title and click one. This fills the title, uses the excerpt as the subtitle and loads the post image as the background. You can edit everything afterwards.
- **Badge:** a small label above the title, such as `NEW`, `UPDATE` or `BLOG` (up to 30 characters).
- **Title** and **Subtitle:** the main text of the graphic.
- **Button text:** adds a button-shaped label under the text (up to 30 characters). It is part of the picture, not a clickable link.

### Layout

- **Quick styles:** eight ready-made looks (Bold, Clean, Midnight, Sunset, Editorial, Neon, Ocean and Mono). A quick style resets the design settings first and then applies its own colors, layout, font and effects, so apply it before fine-tuning. Your content is not changed.
- **Layout:** eight ways to arrange the picture and the text.

| Layout | Description |
|---|---|
| **Full image** | The image fills the whole canvas, with the text on top. |
| **Glass** | A blurred full image, with the text in a frosted glass card. |
| **Split** | The image on one side, the text on a tinted panel. |
| **Browser** | The image inside a browser window mockup. The address bar shows your link text or domain. |
| **Phone** | The image inside a phone mockup. |
| **Card** | The image as a tilted card. |
| **Polaroid** | The image as a tilted instant photo, with the badge or brand name as the caption. |
| **Text only** | No image, only the gradient background and text. |

On tall formats the image and text are stacked. On wide formats they sit side by side.

### Background

- **Gradient presets:** eight ready gradients. **Shuffle** picks random colors.
- **Linear / Radial:** the gradient type. For linear gradients you can also set the **Angle** (0 to 360 degrees).
- **Color 1** and **Color 2:** your own gradient colors.
- **Image / screenshot:** click or drop an image to use instead of the post image. **Remove image** clears it.
- **Auto colors:** takes two dominant colors from the image and sets them as the gradient colors.
- **Image adjustments:** **Zoom** (100 to 300%), **Position X** and **Y**, **Brightness** (50 to 150%), **Saturation** (0 to 200%) and **Blur**. **Reset image adjustments** puts them back.
- **Overlay darkness:** darkens the image so the text stays readable. It appears for the **Full image** and **Glass** layouts only.

### Text

- **Alignment** (left, center, right) and **Vertical position** (top, middle, bottom).
- **Font:** Sans, Serif or Mono.
- **Weight:** Semi, Bold, Extra or Black.
- **Title size**, **Subtitle size** and **Line height.**
- **Uppercase title** and **Text shadow.**
- **Text color:** any color, or one click for white or dark.
- **Button style:** Solid, Outline or Glass. For the solid style you can also choose the **Button color**.
- **Show logo and brand:** shows your site logo and brand name in a footer row. You can then switch the **brand name** on or off, put the brand at the **top** or **bottom**, change the **logo size**, edit the **brand name** and set a **link or call to action** text, for example `example.com`.

### Effects

- **Pattern:** none, dots, grid or lines, with an adjustable **opacity.**
- **Decoration:** none, orbs, rings or glow.
- **Frame:** a border inside the canvas. Set its **thickness** and **color.**
- **Corner radius:** rounds the corners of the whole graphic.

### Export

- **File type:** **PNG**, **JPG** or **WebP.** For JPG and WebP you can set the **Quality** (50 to 100).
- **Resolution:** **1x** exports at the canvas size. **2x** doubles it, which is useful for sharp images on large screens. The final output size is shown below the buttons.
- **Save current design as template:** type a name and click **Save.** Saved templates appear in a list, where you can click **Apply** to load one or **×** to delete it.

## Saving your work

- **Autosave:** every design setting is stored automatically in your browser, so you can close the page and continue later.
- **Templates:** stored in the same place. This means they stay on this browser and this device. They do not follow you to another computer or another browser, and clearing your browser data removes them.
- Your content is not part of the autosave: the selected post, title, subtitle, badge, button text, brand name and image are not remembered. After a reload, the generator starts with the default text and the last used design (layout, colors, text style, effects, size, export settings and the link text).

## How it works

You do not need this to use the tool, but it explains some behavior.

1. The graphic you see is built from regular HTML and CSS at its real pixel size, and scaled down to fit the preview.
2. When you download, the generator makes an invisible copy of the graphic and renders it to an image in your browser, using the open-source libraries *html-to-image* and *JSZip* (loaded from `cdn.jsdelivr.net`).
3. **All sizes (ZIP)** switches through the five standard sizes one by one, renders each, and puts them in a ZIP.
4. Large images are scaled down to a maximum of 1600 px before use, so the export stays reliable.

## Troubleshooting

| Message or problem | Cause and fix |
|---|---|
| **Could not generate the image** | The reason is shown after the message. Large or blocked images are the usual cause. Try a smaller image, or upload the image manually instead of using the post image. |
| The exported image has a blank spot where the post image should be | The image may be hosted on another domain that does not allow it to be copied. Download it and upload it on the **Background** tab. |
| **ZIP library failed to load** | The browser could not load JSZip. Check your internet connection and disable any ad blocker for this page. |
| **Copying images is not supported in this browser** | The Copy button needs a modern browser and a secure (HTTPS) connection. Use **Download** instead. |
| Download does nothing | An ad blocker or a strict network may be blocking the CDN scripts. Disable the blocker for the admin panel and reload. |
| The preview looks different from the download | Check the **Resolution** and the format on the **Export** tab. With the **JPG** type, transparent corners become white. |

---

*This page documents the Marketing Post Generator introduced in RJ Nexus v1.12.0.*
