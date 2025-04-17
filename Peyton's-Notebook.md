# Engineering Notebook

***
Here, we can provide a link to a word doc, google doc, or record our progress right on this page. For me, I will record it right on GitHub.

## Log

#### 10/03/2024
*   I researched more about bandpass filters and how we can see the effects of how it filters out harmonics for signals that we don’t want.  

*   I was tasked with selecting a Low Noise Amplifier to amplify the low-power signal received 

*   I am also getting familiar with how mixers work. I am simulating different mixers in Keysight ADS with their unique s-parameters so that I can see the varying types of mixers 

#### 10/04/2024
*   I researched LNA’s from various sites to choose the most optimal design for simulating 

*   I was assigned multiple tasks for this sprint which will be challenging to complete as I have never worked with some of the hardware components mentioned in the tasks 

*   I spoke with software teammates about their progress and their future tasks that need to accomplished 

#### 10/05/2024
*   I got stuck simulating, trying to find the most optimal LNA but did not find a selection for the day

*   I spent some time organizing Jira and added notes to tasks for a group members to keep in mind

![image](https://github.com/user-attachments/assets/db996234-2609-40f3-bfdd-0d9851605c0b)


#### 10/10/2024 - 10/13/2024
* Hurricane

#### 10/14/2024
*   I finalized the selection of the LNA after simulating positive results.

*   The simulated results showed 30 dB of gain: the s-parameters plot shows the result of the circuit being -26 dB at the desired 24.2 GHz with the initial attenuation being -50 dBm

*   I added the selected part to our components list or budget analysis

![image](https://github.com/user-attachments/assets/650da95c-24dd-4ad5-b64d-0a6f46f13368)


#### 10/18/2024
*   I imported a file from Lucien that encompassed the low level schematic of the downconverter

*   I resimulated the circuit to make sure it ran well in the new file

*   After debugging some issues, I was able to successfully implement the LNA into the systematic design
 

#### 10/24/2024
*   I collaborated with Lucien and Andres about the voltage regulator that we needed for the system

*   It was simple selection when choosing the voltage regulator due to the minimal physical specifications

*   Andres and I found a reliable voltage regulator (highlighted in the figure below) and added the part to the component list

*   On discord I sent the a file of the new version of the systematic design (which encompassed my implementation of the LNA)

![image](https://github.com/user-attachments/assets/c4496086-b37b-42cc-b32d-d748030162be)

#### 10/29/2024

*   I created a student license for Altium where I then proceeded to download it

*   I created a student license for AutoDesk Eagle where I then proceeded to download it 

*   I collaborated with my teammates on finishing the SRS V1 

#### 11/05/2024

*   I reached out to stakeholder to order parts


*   Collaborated with teammates to make sure the software and hardware team are on the same page


#### 11/08/2024 - 11/11/2024

Veterans Day and Career Fair

#### 11/14/2024

*   I added backlog items to Sprint 5 & 6 in Jira

![image](https://github.com/user-attachments/assets/bcc1c91d-3e5a-484f-b069-9472b2ed7952)

*   Started working on the poster for the project

#### 11/18/2024

*   I worked on organizing the poster that is due 11/21/24

*   I added figures for good visuals on the poster 

*   Made sure the agile scrum check would be good by organizing tasks

#### 11/21/2024

*   I added the finishing touches to the poster to look visually appealing with all the necessary content

*   I turned in the Poster V1 today

*   I worked on two sections of the SDD 

 
#### 11/26/2024

*   I worked on touching up revisions for the Poster V2

*   I altered sections on the SRS V2 as well as added document definitions

*   I submitted the final versions of the poster

#### 11/27/2024 - 12/01/2024

*   thanksgiving break

#### 12/05/2024

*   I presented the poster

#### 01/14/2025

*   I started working on the drawing up the dimensions of the antenna mount that needs to be 3D printed

#### 01/16/2025

*   I started to setup our hardware layout of our system in the Anechoic chamber

#### 01/21/2025

*   I printed out the antenna mount with black pla filament and affirmed that the piece would work

#### 01/28/2025

*   I worked on finalizing the SRS

#### 01/30/2025

*   I finished the SRS, and found sizes for resistors and capacitors

#### 02/06/2025

*   I measured the SDR power output with a spectrum analyzer and started researching modulation schemes for coherent signal recovery

#### 02/11/2025

*   I worked on the SDR, researching, and helping the software side with EE-related information

#### 02/13/2025

*   I continued working on researching as this will continue for a while until we reach an acceptable modulation scheme, then optimize it

#### 02/16/2025

*   I started implementing my own .grc files (GNU Radio files) into GNU Radio to test the flowcharts to see if we can achieve optimal performance

#### 02/18/2025

*   I did more research as the prior flowcharts were unsuccessful. However, in the right direction.

#### 02/20/2025

*   I had some success today with Micah as we made a few gain parameters variable, so that we could safely change the gains while transmitting and receiving.

*   I noticed that we were receiving good data in the constellation diagram. However, the results were still very noisy.

*   I plan to research and implement different modulation schemes next time to better optimize our results.


#### 02/25/2025

*   I researched various modulation schemes suitable for video transmission over SDR.

*   I focused on QPSK and 8-PSK due to their balance between data rate and noise resilience.

*   I experimented with the Constellation Modulator and QAM Mod blocks in GNU Radio Companion.

*   Initial tests with QPSK showed cleaner constellation plots than the previous setup but still some rotational ambiguity.

*   I need to look into adding differential coding or specific synchronization blocks to resolve the rotation.

#### 02/27/2025 

*   I implemented Differential PSK Modulator/Demodulator blocks (DBPSK Mod/DBPSK Demod, DQPSK Mod/DQPSK Demod).

*   This significantly improved the stability of the constellation points.

*   I attempted to stream a simple video file, transmission side: File Source -> Throttle -> DQPSK Mod -> UHD USRP Sink.

*   On the receiver side: UHD USRP Source -> DQPSK Demod -> File Sink. The received file was corrupted.

*   I realized that I need proper packet framing and potentially error correction for reliable video data transfer.

#### 03/04/2025 

*   I researched GNU Radio blocks for packet handling. Investigated Packet Encoder/Packet Decoder and Tagged Stream blocks.

*   I started designing a GRC flowchart incorporating packet structure.

*   I decided to use Protocol Formatter and Protocol Parser for more control over packet headers and payloads.

*   I ran into issues understanding how to interface the video stream (likely UDP) with these packet blocks effectively.

#### 03/06/2025

*   I focused on capturing video input into the GRC flowgraph. Explored using Video SDL Source or interfacing with GStreamer via UDP.

*   I successfully set up a UDP Source block to receive a raw video stream (e.g., from VLC or ffmpeg) on a specific port.

*   I need to figure out how to structure this raw data into packets suitable for the Protocol Formatter block.

*   I discussed payload size limitations with Micah.


#### 03/10/2025-03/16/2025 

*   Spring Break- didn't work on it

#### 03/18/2025

*   I worked on fine-tuning synchronization. Experimented with Polyphase Clock Sync and Costas Loop blocks on the receiver side.

*   I adjusted parameters for the Costas Loop (loop bandwidth, order) to get better carrier frequency lock.

*   This seemed to stabilize the demodulation process.

*   The combination of FEC and better sync improved results, but the video output (when piped to a file and viewed later) is still very glitchy and drops frames.

#### 03/20/2025

*   I focused on the video data itself.

*   I realized transmitting raw, uncompressed video requires a very high data rate, likely exceeding the reliable capacity of our current setup.

*   I researched low-latency video compression suitable for streaming (e.g., MPEG Transport Stream with H.264).

*   I plan is to use an external tool like ffmpeg to compress/encapsulate the video into a TS stream, send it via UDP to GRC, packetize it, modulate, transmit, and reverse the process.

#### 03/25/2025

*   I set up an ffmpeg command to capture video input and stream it as an MPEG-TS over UDP.

*   I modified the GRC transmitter: UDP Source -> Packet Encoder -> CC Encoder -> DQPSK Mod -> UHD USRP Sink.

*   I modified the GRC receiver: UHD USRP Source -> Costas Loop -> DQPSK Demod -> CC Decoder -> Packet Decoder -> UDP Sink.

*   I used VLC to try and receive the UDP stream from the GRC receiver. Saw brief moments of recognizable video but mostly grey screen or artifacts.

#### 03/27/2025

*   Troubleshooting the UDP Sink/Source interface between GRC and external applications (ffmpeg/VLC).

*   I ensured IP addresses and ports match.

*   I used Wireshark to monitor UDP traffic. Confirmed packets are leaving the GRC receiver but seem malformed or out of order for VLC.

*   I suspect issues with how Packet Decoder outputs data or potential buffer overflows in the UDP Sink.

#### 04/01/2025

*   I adjusted buffer sizes in the UDP Sink block. Also experimented with the payload size in the Packet Encoder/Decoder to better match typical MTU sizes (around 1472 bytes for Ethernet payloads within UDP).

*   I tested different FEC parameters (code rate, constraint length). A lower code rate (more redundancy) helps but reduces the usable data rate.

*   I slightly more stable video output in VLC, but still frequent freezes and blockiness.

#### 04/03/2025

*   I focused entirely on optimizing the GNU Radio synchronization blocks. Replaced Costas Loop with MPSK Receiver block which combines several sync steps (timing, phase, frequency).

*   I tuned parameters for the MPSK Receiver (alpha, gain_mu, gain_omega, etc.). This seems more robust than the separate blocks.

*   Collaboration session with Micah: we systematically varied SDR gains and filter parameters while monitoring the constellation plot and received UDP stream quality.

*   We found a gain range that minimized clipping but maximized signal power.

#### 04/08/2025

*   I investigated adaptive equalization blocks (LMS DD Equalizer, CMA Equalizer) to compensate for channel fading/multipath effects, which might be contributing to errors.

*   I integrated a CMA Equalizer after the UHD USRP Source and before the MPSK Receiver.

*   I saw a marginal improvement in the constellation diagram clarity, suggesting the equalizer is helping mitigate some channel distortion. Video quality still poor.

#### 04/10/2025

*   I revisited packetization. Explored using Tagged File PDU blocks to handle data as discrete PDUs (Protocol Data Units) rather than continuous streams, potentially simplifying state management.

*   I started refactoring the GRC flowcharts to use PDU-based blocks (PDU to Tagged Stream, Tagged Stream to PDU). This requires changing how data flows between many blocks.

*   I ran out of time before fully testing the PDU approach. Seems promising but needs careful implementation.

#### 04/15/2025

*   I completed the transition to PDU-based flowgraphs for packet handling. Used UDP Source -> Stream to PDU -> PDU Filter (custom block started to add headers) -> CC Encoder -> DQPSK Mod -> UHD USRP Sink. Receiver is the reverse.

*   I'm struggling with creating a custom GRC block (PDU Filter) in Python to correctly add/remove sequence numbers or other metadata to PDUs. Debugging embedded Python blocks in GRC is tricky.

*   Video transmission is currently broken due to PDU handling issues. Don't know how to fix this.

#### 04/17/2025

*   I spent significant time debugging the PDU handling logic. Simplified the approach: used standard Tagged Stream to PDU blocks and relied on the built-in packet blocks (Packet Encoder/Decoder) configured to work with PDUs.

*   I got the PDU flow working again. Tested video transmission using the MPEG-TS over UDP setup.

![image](https://github.com/user-attachments/assets/ffebf837-24f6-446f-a3aa-9ee3ebeca551)

*   We received video over UDP but not over our SDR's unfortunately. 

*   I switched routes due to time-frame and created a simple flowchart that will allow us to transmit a simple audio tone, which will be FM modulated.