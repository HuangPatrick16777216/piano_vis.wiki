# Quick Start
### Follow these steps to export your first animation.

1. Install the Python package: `pip install piano-vis`
    * If you have a previous version installed: `pip install --upgrade piano-vis`
2. Follow this code format:
```
import pianovis

resolution = (1920, 1080)
fps = 30
offset = 1   # Makes the video play one frame earlier than the music

video = pianovis.Video(resolution, fps, offset)
video.add_midi("path1.mid")
video.add_midi("path2.mid")
video.set_audio("audio.mp3")
video.export("video.mp4")
```