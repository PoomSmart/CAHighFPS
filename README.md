# CAHighFPS

Asks enabled CoreAnimation, Metal, and OpenGL apps to use the highest refresh rate of the device, or a custom rate you choose. The app's own request is what changes. WindowServer can still publish a slower interval for thermal limits, Low Power Mode, or Accessibility Limit Frame Rate.

## Settings

Open **Settings → CAHighFPS**:

- **FPS**: Slider from 0 to 120. `0` (default) uses the highest refresh rate of the device. A value at or above that rate does the same. A value between 1 and the display maximum is forced for enabled apps.
- **Systemwide**: Applies the chosen FPS to every app except SpringBoard and those in Blacklisted Apps. Off by default, so existing per-app selections keep working.
- **Applications**: Whitelist used when Systemwide is off. Only these apps get the chosen FPS.
- **Blacklisted Apps**: Apps skipped when Systemwide is on.

Reopen an app after changing settings.

## Part 1: CADisplayLink

Quoting from [Apple](https://developer.apple.com/documentation/quartzcore/cadisplaylink), `CADisplayLink` is a timer object that allows your app to synchronize its drawing to the refresh rate of the display.

### Frame Interval

`frameInterval` is the older `CADisplayLink` property for limiting the callback rate. `1` means one callback per refresh. On a 60Hz display that is 60 FPS. On a ProMotion display it is the panel maximum, not 60. An app that sets `2` is asking for every other refresh.

CAHighFPS rewrites the interval to `round(display maximum / chosen FPS)`, which is `1` when the chosen rate is the display maximum.

### Preferred Frames Per Second

`preferredFramesPerSecond` replaced `frameInterval`. If set to zero, the system will try to match the FPS to the [highest available refresh rate of the device](https://developer.apple.com/documentation/quartzcore/cadisplaylink/1648421-preferredframespersecond). Apps can still set it to `30` or `60`.

CAHighFPS sets it to `0` when using the display maximum, and to the custom FPS otherwise. On a phone, QuartzCore would otherwise raise that request to a 60Hz interval. The tweak answers `CADisableMinimumFrameDurationOnPhone` as true for the app, so the 120 request is sent as 120.

### Preferred Framerate Range

Introduced in [iOS 15](https://developer.apple.com/documentation/quartzcore/cadisplaylink/3875343-preferredframeraterange?language=objc), this is the newer way to dictate the effective FPS. For the display maximum, CAHighFPS sets `minimum` to 30 and `preferred` and `maximum` to the highest rate the display reports. A custom FPS pins `minimum`, `preferred`, and `maximum` to that value.

## Part 2: CAMetalLayer

`maximumDrawableCount` is forced to 2. `-[CAMetalDrawable presentAfterMinimumDuration:]` and `-[MTLCommandBuffer presentDrawable:afterMinimumDuration:]` are called with `1 / chosen FPS`.

`-[CAMetalDrawable present]` does not take a duration. On an adaptive-timing device, QuartzCore fills that in as 0.014 seconds unless `CADisableMinimumFrameDuration` is set. 0.014 seconds is longer than one 120Hz vsync (about 8.33ms) and shorter than two, so the frame misses the next vsync and shows on the one after it. The tweak answers that key as true for the app, so a present with no duration stays eligible for the immediate vsync.

## Part 3: OpenGL ES

`-[EAGLContext presentRenderbuffer:]` passes a duration of 0 into the same QuartzCore path. That path writes 0.014 seconds and the image-queue flags `0xC0000000` when `CADisableMinimumFrameDuration` is not set. The display-link hooks never see this present. Answering that key as true is what lets an OpenGL ES game present on the next 120Hz vsync instead of every other one.

## Everything Else

### Battery: Does it drain your battery?

Because CAHighFPS can request a higher FPS than an app chose, this will consume more energy. Draining may be significant or not. YMMV.
