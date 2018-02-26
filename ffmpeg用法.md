- ffmpeg剪切视频、声音。

`ffmpeg -i "1.mp4" -ss 00:58:33 -to 01:54:42 -vcodec copy -acodec copy "out2.mp4"`

- “itsoffset”开关，调整时间，使视频音频同步。

`ffmpeg -i test.mp4 -itsoffset 2.0 -i test.mp4 -vcodec copy -acodec copy -map 0:0 -map 1:1 outfile.mp4`

itsoffset将让文件1延时2秒，map的文件1将调整音频流2秒延时。
-map “输入文件号”:“流号”
输入文件号：0或1；
流号：0（视频）或1（音频）。


