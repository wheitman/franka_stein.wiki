## Listing webcams in Linux terminal
```
sudo apt install v4l-utils
v4l2-ctl --list-devices
```

Sample output:
```bash
Surface Camera Front: Surface C (usb-0000:00:14.0-2):
	/dev/video0
	/dev/video1
	/dev/video2
	/dev/video3
	/dev/media0
	/dev/media1

Azure Kinect 4K Camera (usb-0000:00:14.0-5.1.3.1):
	/dev/video4
	/dev/video5
	/dev/media2

Azure Kinect Depth Camera (usb-0000:00:14.0-5.1.3.2):
	/dev/video6
	/dev/video7
	/dev/media3
```