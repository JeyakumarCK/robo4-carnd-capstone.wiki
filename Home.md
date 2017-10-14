#  robo4-carnd-capstone wiki!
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