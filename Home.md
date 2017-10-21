#  robo4-carnd-capstone wiki
## Record a rosbag
While all nodes are running, open a new terminal 
```
rosbag record -a
```
will record all topics 

## How to extract images from the rosbag (color)
Terminal 1
```
roscore
```
Terminal 2
```
rosbag play  just_traffic_light.bag
```
Terminal 3
```
rosrun image_view image_saver image:=/image_raw
```

## Make video from jpgs
Using ffmpeg with images called processedleft0001.jpg, etc
Run from within that folder

```ffmpeg -r 40 -f image2 -s 1920x1080 -i processedleft%04d.jpg -vcodec libx264 -crf 25  -pix_fmt yuv420p processed.mp4```

## Reduce resolution of existing video 
* the `-1` keeps aspect ratio; height or width must be even numbers though.
```
ffmpeg -i inferred.mp4 -vf scale=602:-1 video_602.mp4 -hide_banner
```
