# Supported PC Browsers for WebVR:
- [x] Chromium (Tested WebVR 1.1 Build Oct 29) [1]
	- [x] Oculus Rift
	- [x] HTC Vive
- [x] Firefox Nightly (53.0a1) [2]
	- [x] Oculus Rift
	- [x] HTC Vive

[1]: Needs webm format (vp8/vp9) video to test

[2]: Supports all VoD and Live HTML5 video formats

# Mac/PC Browsers for polyfill pan and scan:
- [x] Chrome (Tested 54.0.2840.99 m 64-bit)
- [x] Safari (Tested Version 10.0.1 (12602.2.14.0.7) [3]
- [x] Firefox (Tested 50.0.1 PC)
- [x] IE Edge
- [ ] IE 11 Windows 10 *(Not working)*

[3] [Needs same domain / local workaround on macOS 10.10.X and 10.11.X](https://bugs.webkit.org/show_bug.cgi?id=135379)

# Mobile:
- [x] Android Chrome (polyfill) [4]
	- [x] Galaxy S6 (Tested Chrome 54.0.2840.85)
        - [x] Galaxy S7 (Tested Chrome 54.0.2840.68)
        - [x] Nexus 5/6 (Tested Chrome 54.0.2840.85)
        - [x] Pixel (Tested Chrome M56 - better performance on M57/M58)
	- [ ] "Android Internet Browser" - No asserted support

[4]: Mobile Chrome -> M56 "Native" WebVR support available under "Origin Trial" for Daydream Devices.

- [x] iOS 10 Safari (polyfill)
	- [x] iPhone 7
	- [x] iPhone 6s
	- [x] iPhone 5s/6 - Performance is very average, with strobing video on pan.
- GearVR
	- [x] Samsung Internet Browser for GearVR (WebVR support) [5]

[5]: Page can be opened Samsung Internet for Android, then you can place your phone inside the GearVR. Tracking performance has improved in most recent version, but is still not great.

Uses:
- Open the playback page on polyfill browsers I want to "pan and scan"
- On mobile polyfill I want to pan and scan or magic window or go to cardboard mode
- On WebVR devices I want to be able to enter/exit vr mode and cast directly to HMD
- Test the above with an embedded iframe