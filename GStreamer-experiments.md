Some Jetson examples: https://devtalk.nvidia.com/default/topic/1024927/?comment=5213397

Network stream Jetson cameras as 720x480 JPEG:

    gst-launch-1.0 nvcamerasrc ! 'video/x-raw(memory:NVMM),width=720,height=480' ! nvjpegenc ! tcpserversink host=$JETSON_IP port=5000

Connect to Jetson camera server from Mac as JPEG:

    gst-launch-1.0 tcpclientsrc host=$JETSON_IP port=5000 ! jpegdec ! videoconvert ! osxvideosink

