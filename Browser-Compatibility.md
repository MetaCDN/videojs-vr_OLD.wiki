# Supported PC Browsers for WebVR:
- [x] Chromium (Tested WebVR 1.1 Build June 6 2017) [1]
	- [x] Oculus Rift
	- [x] HTC Vive
- [x] Firefox (55.0.1 64-Bit) [2]
	- [x] Oculus Rift
	- [x] HTC Vive

[1]: Needs webm format (vp8/vp9) video to test

[2]: Supports all VoD and Live HTML5 video formats

# Mac/PC Browsers for polyfill pan and scan:
- [x] Chrome (Tested 60.0.3112.90 m 64-bit)
- [x] Safari (Tested Version  10.1.2 (12603.3.8)
- [x] Firefox (Tested 54.0.1 64-Bit Mac)
- [x] IE Edge
- [ ] IE 11 Windows 10 *(Not working)*

# Mobile:
- [x] Android Chrome (polyfill) [4]
	- [x] Galaxy S6 (Tested Chrome 59.0.3071.125)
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
	- [x] Oculus Browser for GearVR
	- [x] Samsung Internet Browser for GearVR (WebVR support) [5]

[5]: Page can be opened Samsung Internet for Android, then you can place your phone inside the GearVR. Tracking performance has improved in most recent version, but is still not great.

Uses:
- Open the playback page on polyfill browsers I want to "pan and scan"
- On mobile polyfill I want to pan and scan or magic window or go to cardboard mode
- On WebVR devices I want to be able to enter/exit vr mode and cast directly to HMD
- Test the above with an embedded iframe