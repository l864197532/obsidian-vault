~~~

/usr/local/srs/objs/ffmpeg/bin/ffmpeg -rtsp_transport tcp \ > -i rtsp://admin:hik123456@192.168.0.64:554/Streaming/Channels/101 \ > -vcodec libx264 -preset veryfast -tune zerolatency -acodec aac -f flv \ > rtmp://61.240.156.49:60639/live/101

mkdir -p ./objs/ffmpeg-ingest-__defaultVhost__-live/


tail -f ./objs/ffmpeg-ingest-__defaultVhost__-live-livestream.log
