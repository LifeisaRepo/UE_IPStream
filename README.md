# IPStreamMedia

An Unreal Engine 5.3 plugin for playing live RTSP camera streams through Unreal's Media Framework, with FFmpeg doing the decoding. The end goal is a live camera feed on an in-game monitor.

Still a work in progress, but the core works now. You give a normal Media Player an `rtsp://` URL with IPStreamMedia as its player, and the live video plays on a Media Texture like any other media. Sound plays through a Media Sound Component, in sync with the picture. Decoding runs on its own thread, it tries to reconnect if the stream drops, and the usual Media Player events fire (opened, failed, suspended, resumed, closed). Blueprint can also read the video's size, frame rate and codec.

On my setup it's about 250 ms from camera to screen. Profiling with Unreal Insights (OBS stream, no B-frames) shows the plugin itself takes about 10 ms from packet to GPU upload, and only about 1 ms of that is actual work. Method and numbers: [Docs/Latency.md](Docs/Latency.md)

Packaged demo and plugin: [v0.2.0-beta](https://github.com/LifeisaRepo/UE_IPStream/releases/tag/v0.2.0-beta)

Tested with one camera (H.265, 720p and 1080p, 25 fps) and local OBS / MediaMTX streams (H.264, 23.976 to 60 fps, AAC and PCM sound) so far.

I'm writing about the whole process as I go. Start here: [IPStreamMedia #1](https://sanjyotdahale.dev/devlogs/2026/08/23/ipstream_1.html)

Windows only for now.

## License

My code is MIT, see [LICENSE.md](LICENSE.md). FFmpeg is LGPL v3 and ships with its own license and notice in [Plugins/IPStreamMedia/ThirdParty/FFmpeg](Plugins/IPStreamMedia/ThirdParty/FFmpeg/).
