#### GNU Radio Flowcharts and commands

**CMD commands

##
**UDP simulation follow the order.**


* Start the receiver Gnuradio

python3 dvbs2_rx_v2.py

* Start the receiver

ffplay -i udp://127.0.0.1:12348?buffer_size=65535 -vf "fps=30,scale=640:480" -fflags nobuffer

* Start the transmitter Gnuradio

python3 dvbs2_tx_v2.py

* Start the transmitter

ffmpeg -re -f v4l2 -i /dev/video0 \
-c:v libx264 -preset ultrafast -tune zerolatency -b:v 5M -r 30 -s 640x480 \
-f mpegts "udp://127.0.0.1:12347?pkt_size=1472"



##
**File .ts simulation and real life **

Gnuradio flowcharts don't work, because of these errors 

bbdeheader_bb ⚠️ Baseband header invalid (dfl > kbch - 80).

bbdeheader_bb ⚠️ Baseband header invalid (dfl not a multiple of 8).

bbdeheader_bb ⚠️ Baseband header invalid (syncd > dfl).


* Clean up previous files

kill $(jobs -p) 2>/dev/null

rm -f /tmp/video.ts /tmp/received.ts

rm -f /tmp/video.ts /tmp/received.ts

* Create the transmitter file and receiver pipe

touch /tmp/video.ts

mkfifo /tmp/received.ts

* Start the transmitter

ffmpeg -f v4l2 -i /dev/video0 -c:v libx264 -preset ultrafast -tune zerolatency -b:v 5M -r 30 -s 640x480 -f mpegts /tmp/video.ts

* Start the receiver

ffplay -i /tmp/received.ts -vf "fps=30,scale=640:480" -fflags nobuffer









* 