# Video Shrink

Drop a video, pick where it has to fit — WhatsApp 16 MB, Discord 25/500 MB, Email 25 MB, Instagram 100 MB, or a custom size — and shrink it.

- Bitrate calculated from target size ÷ duration (8% safety margin), resolution auto-scales to stay watchable
- Re-encoded on-device via canvas `captureStream` + `MediaRecorder`; nothing is uploaded
- Options (☰): max height, fps, audio bitrate, MP4/WebM
- Before/after size, preview, download; "shrink again, tighter" if the encoder overshoots

Honest limits: encoding runs in real time; output codec depends on the browser (Chrome/Edge usually WebM, Safari/iPhone MP4). MOV/HEVC input only where the browser decodes it.

Live: https://sabertoothlyon.github.io/video-shrink/
