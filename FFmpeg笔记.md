# >压缩视频<
`ffmpeg -ss 00:20:00 -t 60 -i input -c:v hevc -s 1280x720 -aspect 1280x720 -r:v 25 -b:v 1000k -preset:v medium -tune:v psnr -profile:v main -level:v 3.1 -c:a aac -ac 2 -ar 44100 -b:a 64k /Users/john/Desktop/output.mp4`

# >合并视频<
ffmpeg -f concat -i /Users/john/Downloads/待整理/合并视频/filelist.txt \
-c copy \
-movflags +faststart \
/Users/john/Downloads/待整理/合并视频/output.mp4


# >导入元数据<
ffmpeg -i /Users/john/Downloads/待整理/视频压缩/meta.txt -i input -c copy output


# >MP4添加字母流<
ffmpeg -i input.mp4 -i input.srt -c copy -c:s mov_text -tag:s:s:0 tx3g output.mp4


# >视频元数据<
;FFMETADATA1
title=标题
artist=艺术家
description=描述
genre=流派
date=2019-11-14
copyright=仅供学习测试所用，请勿传播，版权归原公司所有.
encoded_by=John Mao
[CHAPTER]
TIMEBASE=1/1000
START=0
END=0050577
title=章节1
[CHAPTER]
TIMEBASE=1/1000
START=0050577
END=0120082
title=章节2
[CHAPTER]
TIMEBASE=1/1000
START=0120082
END=0223755
title=章节3


# >音乐元数据<
;FFMETADATA1
title=沉默是金
artist=张国荣
album=Ultimate
album_artist=张国荣
composer=张国荣
genre=Pop
track=1/15
disc=1/2
date=1991-1-1
description=
encoded_by=John Mao
copyright=仅供学习测试所用，请勿传播，版权归原公司所有.
lyrics=作曲 :\
作词:\