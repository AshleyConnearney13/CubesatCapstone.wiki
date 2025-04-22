#### Set up

* We used a Linux (Ubuntu) Virtual Box
<img width="634" alt="image" src="https://github.com/user-attachments/assets/1c709b31-3e69-481a-894e-8be324b4ad54" />

* This is the Ubuntu Version
<img width="444" alt="image" src="https://github.com/user-attachments/assets/71e19e8e-7ba3-4b04-a9ca-d3f97eefbb64" />

* This is the Gnuradio Version
<img width="832" alt="image" src="https://github.com/user-attachments/assets/766485fb-e344-456e-8bf1-372d5aa41748" />
<img width="496" alt="image" src="https://github.com/user-attachments/assets/3c79352f-7ebe-4aae-9238-4d2cd52cf978" />
#### GNU Radio Flowcharts and commands

##
                                                                CMD commands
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
**This is good for simulation, it means it is trying to read the bytes being received from the Gnuradio (Show the live stream)**

<img width="635" alt="image" src="https://github.com/user-attachments/assets/5e4d6e7c-5dbc-4316-8012-0aa1feab7f52" />

**This means the video stream is being made**

<img width="637" alt="image" src="https://github.com/user-attachments/assets/efe20c5d-eaf1-4760-b319-01bd4bff52bf" />

##
**File .ts simulation and real life**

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