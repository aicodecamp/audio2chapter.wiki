Welcome to the audio2chapter wiki!


install ffmpeg  - https://ffmpeg.zeranoe.com/builds/

>ffprobe the.mp3
```
 Duration: 03:01:10.80, start: 0.050111, bitrate: 35 kb/s
    Chapter #0:0: start 0.000000, end 213.531000
    Metadata:
      title           : Chapter 1
    Chapter #0:1: start 213.531000, end 462.077000
    Metadata:
      title           : Chapter 2
    Chapter #0:2: start 462.077000, end 598.982000
```
split
```
ffmpeg -i the.mp3 -acodec copy -t 3:34 -ss 0:00:00 0001.mp3
ffmpeg -i the.mp3 -acodec copy -t 4:09 -ss 0:03:33 0002.mp3

```