
- ffmpeg剪切视频、声音。

`ffmpeg -i "1.mp4" -ss 00:58:33 -to 01:54:42 -vcodec copy -acodec copy "out2.mp4"`

- “itsoffset”开关，调整时间，使视频音频同步。

`ffmpeg -i test.mp4 -itsoffset 2.0 -i test.mp4 -vcodec copy -acodec copy -map 0:0 -map 1:1 outfile.mp4`

itsoffset将让文件1延时2秒，map的文件1将调整音频流2秒延时。
-map “输入文件号”:“流号”
输入文件号：0或1；
流号：0（视频）或1（音频）。

   - itsoffset正确方法：
      不要用`-vcodec copy -acodec copy`，不然不按最小时间单位转换视频和音频，导致`-itsoffset`无效。

     `ffmpeg -y -i "2.mp4" -itsoffset 00:00:00.150 -i "2.mp4" -map 0:a -map 1:v "Video2.mp4"`（音频向前移动X秒）

# 解释
“-map 0:1” means first input file mentioned on the command-line and its stream 1 (audio)
“-map 1:0” means second input file and stream 0 (video)
“-map 1:1” means second input file and stream 1 (audio)

“Itsoffset” is used with a specific amount of time that you want to apply to a file. If the audio is off by 1 second, you might type -itsoffset 1.0 (or -itsoffset 00:00:01.0000). Itsoffset applies to both streams of a file, and we use “map” to split out the stream we want to change. This is why we have to specify the input file twice, once for the stream we don’t change, and once for the stream we do change.

I’ll talk more about how to find the correct time shortly.

“-itsoffset 1.0 -i clip.mts” means to apply a 1 second delay to the input file clip.mts

