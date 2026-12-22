# CrossTube
🎨📺 Crosstube — Material 3 Expressive &amp; AMOLED YouTube/Shorts client prototype with a spring-morphing dock, TV-code auth UI, SponsorBlock markers, and 50+ settings.
<img width="764" height="1598" alt="d22fd562-dbc3-41d9-a71a-2da47197fb1b" src="https://github.com/user-attachments/assets/0eff6ee7-e60d-4d43-b54b-62e0466994df" /><img width="768" height="1601" alt="dc3a52c4-afef-46cb-9a34-fc4a87254feb" src="https://github.com/user-attachments/assets/32f2ea40-3591-4423-879d-623dcb3fb048" /><img width="760" height="1598" alt="8863aec5-b14c-44f0-95cb-e737daeec054" src="https://github.com/user-attachments/assets/61809e22-8874-4ca0-b7a6-9630a28e5512" />



A Material 3 Expressive video and Shorts client prototype designed for AMOLED Black, Tonal Dark, and Pixel Light modes — built to pair cleanly with a native Android / Android TV bridge (window.NativeTubeBridge) and Media3 playback handoff.

✨ Highlights
🎨 Material 3 Expressive UI: Stepped pixel cuts, asymmetric squircles, and dynamic accent palettes (Blue, Emerald, Rose, Amber, Violet)
🖤 True AMOLED Support: Pure #000000 black surfaces alongside tonal dark and light themes
🧭 Morphing Floating Dock: Smoothly collapses into a circular Search button on scroll down, expands on scroll up, and hides inside fullscreen Shorts
🎬 Player & SponsorBlock Stage: 16:9 playback shell with segment markers, speed controls, and native bridge hooks
📱 Fullscreen Shorts: Edge-to-edge vertical snap feed with quick action controls and a floating back button
⚙️ 50+ Customization Toggles: Grouped settings persisted in localStorage with JSON export and reset
📺 TV Code Auth Modal: Device-code linking flow UI ([google.com/device](https://google.com/device)) ready for native OAuth polling
🔌 Architecture Note
crosstube_expressive.html is a self-contained UI prototype (using demo items in browser preview mode).
Real feeds, token refresh, and stream resolution belong in your native wrapper (e.g., Kotlin + Media3 / Android TV leanback) behind window.NativeTubeBridge.
