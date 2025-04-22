#### Set up

* We used a Linux (Ubuntu) Virtual Box
<img width="634" alt="image" src="https://github.com/user-attachments/assets/1c709b31-3e69-481a-894e-8be324b4ad54" />

* This is the Ubuntu Version
<img width="444" alt="image" src="https://github.com/user-attachments/assets/71e19e8e-7ba3-4b04-a9ca-d3f97eefbb64" />

* This is the Gnuradio Version
<img width="832" alt="image" src="https://github.com/user-attachments/assets/766485fb-e344-456e-8bf1-372d5aa41748" />
<img width="496" alt="image" src="https://github.com/user-attachments/assets/3c79352f-7ebe-4aae-9238-4d2cd52cf978" />

## 
**GNU Radio Flowcharts and commands**

Flowcharts in the Code tab "cubeSatFlowcharts"
**READ THE READ ME FILE**

                                                       **CMD COMMANDS**
**UDP simulation follow the order.**

**It takes about 2 minutes to start showing the video (be patient)**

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


**Tx signal**

<img width="833" alt="image" src="https://github.com/user-attachments/assets/6e7b1988-444b-48f7-9135-ec85ae35487e" />

<img width="832" alt="image" src="https://github.com/user-attachments/assets/2e7d7d98-4dab-4645-b420-0b7f5c03bd41" />

<img width="830" alt="image" src="https://github.com/user-attachments/assets/5bb17ce4-dddd-43b3-904e-be361c7251c3" />

<img width="830" alt="image" src="https://github.com/user-attachments/assets/6b7dba1f-f389-424b-999c-5dbc86601594" />


**Rx signal**

<img width="826" alt="image" src="https://github.com/user-attachments/assets/da3b1498-e2c9-49cb-b388-216c66bc801b" />

<img width="830" alt="image" src="https://github.com/user-attachments/assets/1fdd1f47-dbd0-40b2-95c9-a3bee74ab788" />

<img width="832" alt="image" src="https://github.com/user-attachments/assets/325daf3d-e61f-4b06-8c4c-547cf43f1fe0" />

<img width="829" alt="image" src="https://github.com/user-attachments/assets/e79c7b94-a067-42e4-a51b-0b25f6c0f6a2" />

<img width="832" alt="image" src="https://github.com/user-attachments/assets/396f96b2-e7eb-491b-ac6b-c85b8d534104" />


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