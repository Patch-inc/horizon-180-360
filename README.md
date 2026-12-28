# Horizon 180–360

**English** · [Italiano](README.it.md)

I built Horizon with the help of AI so I could open a panoramic photo or video, look around and check how the camera stored the scene. The viewer runs in a single HTML file on a phone or computer. You can try it with the built-in Alpine lake before opening any of your own files.

[**Open in browser**](https://patch-inc.github.io/horizon-180-360/) · [Download HTML](https://github.com/Patch-inc/horizon-180-360/releases/download/web-2026-12-28/Horizon-180-360.html) · [Release notes and checksums](https://github.com/Patch-inc/horizon-180-360/releases/tag/web-2026-12-28)

![Built-in Alpine lake in 360° view](screenshots/lake.png)

## Try it in a minute

1. Follow **Open in browser** above or download `Horizon-180-360.html` and open it in a modern browser. If you downloaded the source ZIP, extract it and open [`index.html`](index.html). No installation or build step is required.
2. The screenshots show the English interface. On first launch, click the globe marked **IT** and select **English** from the 18 languages available. Horizon remembers your choice when browser storage is enabled.
3. Select **Explore the lake**. Drag to turn around, pinch to zoom and press **R** or the center button to return to the starting view.
4. Select **Auto-rotate**, the circular arrows beside the crosshair, to take a slow tour of the lake. Tap or drag the image to stop. This control appears only for complete 360° panoramas.
5. Choose **Open file** or drop a photo or video onto the page. Horizon opens one file at a time.

To check the direction of movement, open **View → Open the 360° test grid**. Drag until you see **FRONT**, **RIGHT**, **BACK** and **LEFT**, then look up and down. This replaces the current view with a test pattern.

<details>
<summary>The built-in 360° test grid</summary>

![The built-in 360° test grid](screenshots/grid.png)

</details>

## Which format should I choose?

Start with **View → File interpretation → Automatic**. If the scene looks stretched or doubled, choose **Show original** and check the whole frame. **Show panorama** restores your previous format and eye selection. Use the table below to decide whether to override the automatic choice.

| What the original contains | Setting to try |
| --- | --- |
| One stitched panorama covering the full sphere, usually twice as wide as it is high | **360° · monoscopic** |
| Two similar views of the front hemisphere next to each other | **180° · stereo SBS** |
| One view of the front hemisphere | **180° · monoscopic** |
| Two panoramic views stacked vertically | Choose the matching **180°** or **360°** top/bottom preset |
| Two full spherical panoramas next to each other | **360° · stereo SBS** |
| An ordinary photo or video | **Original image · flat** |

For example, a 3840 × 1920 frame could hold either a single 360° panorama or two 1920 × 1920 views of a VR180 scene. If you see two almost identical views, try the 180° SBS setting and switch between **Left** and **Right**. Horizon displays **one eye at a time** on a regular screen.

**Two circles from a 360° camera?** The front and rear lenses capture different directions. Stitch the original files in the camera software first, then export a 2:1 equirectangular JPG or MP4. Opening an INSV or LRV file in Horizon brings up import instructions. For an Insta360 camera, see the [Studio export guide](https://onlinemanual.insta360.com/studio/en-us/operation-guide/file-management/instructions-for-vr-panoramic-video-editing-and-export).

## Controls

| Action | Mouse, touch or keyboard |
| --- | --- |
| Look around | Drag with a finger or mouse, or use **Shift + arrow keys** |
| Pan in 360° mode | Mouse wheel for vertical movement, **Shift + wheel** for horizontal movement |
| Zoom | Pinch or press **+ / −**. Use **Ctrl + wheel** in 360° mode or the wheel alone in 180° mode |
| Center the view and reset zoom | **R** |
| Full screen | **F** |
| Play or pause a video | **Space** |
| Skip 10 seconds when the duration is known | **← / →** |
| Mute or unmute | **M** |

If a shortcut does nothing, close any open panel and click the panorama. In **View**, use **Horizon rotation** to level a tilted scene. In **Appearance**, choose a light or dark theme or schedule both using your device’s clock. If you enable reduced motion on your device, zoom and recentering take effect immediately.

## Files, quality and conversion

- **Photos.** JPEG, PNG, WebP and AVIF use the browser’s image decoder. Opening a DNG starts RAW development. If that fails, you can still try an embedded JPEG preview offline. Horizon checks the next preview if the first is unreadable. A preview can be smaller than the original.
- **Videos.** Horizon accepts MP4, M4V, MOV, WebM, MKV and AVI files. Playback depends on the codecs available to the browser. Open **File & quality** during playback to check the codec, decoded dimensions and texture size. Frame counters update while the panel is open if the browser reports them.
- **Slow or unstable rendering.** Try **Light** view quality, then reduce **Image resolution** to 4096 or 2048 pixels. The first setting changes the number of pixels drawn on screen. The second scales the display copy and leaves the original intact. Horizon uses WebGL and can fall back to a lower-resolution Canvas renderer.

**Convert video** is experimental. Choose **Convert to H.264 + AAC** if the video codec is unsupported. If the video already plays and only the audio needs conversion, **Copy video + convert audio** preserves the video stream. The converter uses the first video track and the first audio track, if present. It skips subtitles and extra tracks.

Select **Save converted MP4** before closing the file or opening another one. The result stays in memory until saved. The viewer refuses conversion for inputs of 2 GiB or larger, and smaller files can still exceed available memory. Reopening an exported MP4 may require selecting the panorama format again.

## What stays on the device

The downloaded page can display the demos and media supported by the browser offline. Horizon reads your selected file locally and has no media upload step. It stores language and appearance preferences in browser storage when available.

Two operations load external software from **jsDelivr**. These requests require a connection unless cached. The downloaded code runs in a browser worker and processes the selected file on the device. For fully offline use, stick to the built-in demos and files the browser can decode directly.

| Operation | External component | License declared by the package |
| --- | --- | --- |
| Opening a DNG | [dcraw.js](https://github.com/zfedoran/dcraw.js) by Zelimir Fedoran | [dcraw 1.0.3 · GPL-2.0](https://cdn.jsdelivr.net/npm/dcraw@1.0.3/package.json) |
| Starting MP4 conversion | [FFmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) and its contributors | [@ffmpeg/core 0.12.10 · GPL-2.0-or-later](https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.10/package.json) |

The repository references these optional engines by URL. Their licenses apply to the respective components.

## How automatic detection works

The HTML contains the interface, styles, JavaScript, rendering shaders, lake image and test grid generator. The player reads standard GPano/XMP from JPEG files, Spherical Video V1/V2 from MP4 or MOV files and projection headers from Matroska or WebM. It can apply crop, orientation and eye layout from supported metadata.

When metadata is missing, the filename and frame dimensions provide hints. For example, `360p` alone describes a resolution. A square photo with `180` in the filename may be a single view. Horizon also accounts for right-eye-first stereo metadata. For cropped GPano photos, it keeps the center of the view within the photographed area. Uncaptured areas may still appear at the edges.

Large headers, extended XMP or multiple video tracks may require a manual choice. Manual format selection bypasses metadata-based orientation and cropping. Choose **Read format again** to restore automatic detection.

Horizon supports equirectangular panoramas and an ideal equidistant fisheye projection for 180° content. Output is 8-bit SDR. The viewer has no WebXR headset mode, motion-sensor controls, lens stitching, calibrated VR180 mesh support or native HDR output.

## Tests for the December 28 update

The tests in Chromium on Linux covered WebGL and Canvas 2D, simulated touch gestures and layouts in all 18 languages at eight widths from 320 to 844 pixels. The synthetic JPEG, DNG, MP4 and WebM samples included three stereo videos with the right eye stored first. Opening files directly from the iOS Files app and playback on physical phones remain unverified.

## How I used AI

I used ChatGPT and OpenAI Codex to help me develop the viewer and document its controls and limitations. The app itself uses browser APIs and media decoders to display files. It does not send photos or videos to an AI service.
