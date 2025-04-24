# Engineering Notebook

***
Here, we can provide a link to a word doc, google doc, or record our progress right on this page. For me, I will record it right on GitHub.

## Log

#### 10/03/2024
* Attempted to connect the HackRF to my computer. Had difficulties trying to get the Linux operating system to recognize it as connected.
* Installed HackRF tools on the Linux machine.


#### 10/04/2024
* Searched for a method to have Linux system recognize external devices to allow the use of HackRF's tools
* Reviewed coding standard for GNURadio.

#### 10/05/2024
* Created the Engineering Notebook pages for team members.
* Continued research on Linux issue: [Found possible solution](https://askubuntu.com/questions/285539/detect-and-mount-devices#:~:text=sudo%20lsusb%20will%20tell%20you%20what%20USB%20devices%20Linux%20detects.)

#### 10/07/2024
* Worked on SRS to move requirements to the document and reviewed the current list of requirements.
* Continued work on getting connection from System to Linux.
* Was able to get the hackrf to be recognized on Linux system.

![image](https://github.com/user-attachments/assets/d2b27b91-5d0c-49a7-916c-3caaca03c65a)


#### 10/09/2024
* Updated the hackrf's firmware to the latest version (see below).

![image](https://github.com/user-attachments/assets/3df0258a-676c-4353-aa4b-22960b30882c)

* Successfully ran a test retrieval of signal.

![image](https://github.com/user-attachments/assets/11719df5-d507-41d5-aebd-f4f240d24a7b)

* Installed dependencies like Volk to allow gnuRadio to work on Linux.

![image](https://github.com/user-attachments/assets/29b64a5f-3fba-4cdb-af79-0f3df5653116)

#### 10/10/2024 - 10/13/2024
* Hurricane

#### 10/14/2024
* Ran another test to recieve on SDR.
* Worked on SRS.
* Finished reviewing GNU Radio Coding Documentation.
* Will start planning for the next steps such as Python GUI implementation and flowchart designs using GNURadio.
* Will also start looking at constellation design and continue review in GNURadio Docs.

#### 10/15/2024
* Worked on SDR
* Updated firmware on second SDR
* Looked at constellation designs
* Planned for next sprint

#### 10/18/2024
* Continued work on SDR
* Brainstormed some requirements

#### 10/22/2024
* Worked on GNU Radio
* Tested flow graph 
* Researched how to receive a frequency on the SDR 

#### 10/23/2024
* Met with the software members to work on SRS sections

#### 10/24/2024
* Worked on transmitting SDR
* Below is a screenshot of the live feed from the retrieval
![image](https://github.com/user-attachments/assets/23ad79b5-e9dc-4097-8edb-380c4c1b4abc)
* Familiarize more with Python QT and GNURadio working with HackRF One SDR.

#### 10/29/2024
* Got a better idea of how to get the x-axis to expand its range (zooming in and out).

#### 10/31/2024
* Worked on flow chart on GNU Radio
* Reviewed the [Video](https://www.youtube.com/watch?v=QpkdgfreotA) to better understand building transmitting flowcharts.
* Assisted in the installation of tools on the second computer.
* Wore clown costume to class

#### 11/2/2024
* Continued work on SDD Version 1. (Check Revision history for specifics)
* Continued SDR & Flowgraph development work to allow for transmissions from HackRFs through GNURadio. (Will provide images below)
![image](https://github.com/user-attachments/assets/24e2549b-349d-433e-bd7e-f35af5250281)
![image](https://github.com/user-attachments/assets/5d34ba07-c27f-42ee-97a1-c28e50651cac)
This is the GUI interface of what is being transmitted. I used a simple flowgraph to transmit a short repeating audio file and allowed a separate FM radio to receive the signal the HackRF was transmitting. The sound difference is likely from the sample rate being a lot higher than the audio file's rate.
* Designed diagram (First iteration):
![image](https://github.com/user-attachments/assets/b7eab0ca-93eb-43fb-96e7-42a5fbf661f2)


#### 11/3/2024
* Continued work on SDD Version 1. (Check Revision history for specifics)
* Thought of contingencies that could happen to the project such as loss of support or updating the GNU Radio library.
* Designed diagram (First iteration):

![image](https://github.com/user-attachments/assets/a7bc9296-f60a-4ca0-899c-b16a07599c17)
* Continued to refine knowledge of building flowcharts in GNU Radio and debugged issues.
* Reading up on Docs for [BPSK](https://wiki.gnuradio.org/index.php?title=Simulation_example:_BPSK_Demodulation) and [QPSK mod and demod](https://wiki.gnuradio.org/index.php?title=QPSK_Mod_and_Demod). May need their example flowcharts?

#### 11/6/2024
* Continued work on SDD. Created the following diagrams:
![image](https://github.com/user-attachments/assets/b610414e-12be-4b02-a5c9-0f634ae0e3d0)
![image](https://github.com/user-attachments/assets/c78d4fdc-1bd2-4201-bf3e-47155aab3c1b)
![image](https://github.com/user-attachments/assets/e564439d-b818-4aee-84ad-c0eefa2af535)

#### 11/5/2024
* As per the solution, we are attempting to send at the desired of 4.2GHz
![image](https://github.com/user-attachments/assets/dabff465-8aec-4e16-a4e9-0386cc6ba171)
* Must be continued in testing as output is not as expected currently.

#### 11/7/2024
* Presentation

#### 11/8/2024
*Updated the diagrams in the SDD.

#### 11/9/2024
* Downloaded reference for [QPSK constellation](https://wiki.gnuradio.org/images/7/7d/Qpsk_stage1.grc) and ran with desired variables.
* Below are screenshots and GIFs of it.

![ConstellationHackRF](https://github.com/user-attachments/assets/45d1c11b-f4ff-499c-a0da-6b6150ed17bb)

![image](https://github.com/user-attachments/assets/81084c92-92b1-42af-a327-4b9be289e4b5)

![image](https://github.com/user-attachments/assets/9c37a48a-f552-4730-8a7e-7d5cf7758b62)

* This flowchart needs some debugging though. Will continue on that as there are various issues with it.

#### 11/12/2024
* Continued research and work on tranmissions. (Same from 11/9/2024)
* Discussed the next steps with members such as [DQPSK](https://www.ti.com/lit/an/spra341/spra341.pdf)
* Might not be necessary if data stays the same through transmission.

#### 11/13/2024

* Did some viewing and research on [Costas Loop](https://wiki.gnuradio.org/index.php?title=Costas_Loop)

#### 11/14/2024

* Learned about [Band Pass Filter](https://wiki.gnuradio.org/index.php/Band_Pass_Filter)
* We will have to ensure that the sources are retrieving the correct signals without loss of data or noise.
* This can be simulated through the GNU Radio blocks.

#### 11/16/2024

* Added software points to poster

#### 11/17/2024
* The screenshots below represent the progress toward retrieval of QPSK signals on HackRF.
* The constellation is using a virtual source, therefore, it is not an accurate depiction of the two SDR's communicating.
* I will have to continue to figure out how to configure them to communicate.
* However, it is a step in the right direction to view the constellations live.

![Untitled video - Made with Clipchamp](https://github.com/user-attachments/assets/9264ef84-dc81-485f-937e-17b1a7962f00)
![image](https://github.com/user-attachments/assets/f4b28fc6-aa93-40b1-aeea-1bcc79e67ac4)
![image](https://github.com/user-attachments/assets/6055d5ec-7e3d-452a-b017-a3cadbc924ed)
^Flowchart from GNURadio Wiki page. Will need to be modified to fit our needs like the transmission.

![image](https://github.com/user-attachments/assets/4bda37f5-95b1-4ed1-9d7e-974228228312)

* A file source containing the HackRF transmission may be needed. Here I attached a small generation flow chart to create the data file to be attached to the other flow charts.
![image](https://github.com/user-attachments/assets/ec8e74af-1b82-4da5-a735-005aacfd0b0f)

#### 11/18/2024
* Continued research for QPSK and SDD V1 information (Basically same as above).

#### 11/19/2024
* Continued SDD work and prepared more screenshots and diagram modifications. 
* Modified some of the diagrams such as the system architecture diagram to fit the Poster.
* Updated the GitHub page to include the new documents and workflow sections.

#### 11/21/2024
* Applied finishing touches for V1 SDD. This included adding a more in-depth analysis of the block used in GNU-Radio
* Cleaned up some of sectioning such as the table of contents, sections 4 & 5 of the software sections.

#### 11/22/2024
*Updated Jira for software items.
 
#### 11/24/2024
* Reviewed SRS feedback and determined what needs to be fixed.
* The sections of the SRS that I specifically need to be addressed are:
  * Revisit Section 3 in its entirety.
  * Flesh out 4.1 and 4.4 (update 4.3 and 4.5)
  * Update section 2.5 to include Ubuntu Linux version, GNU Radio version, HackRF firmware version.
* Fun part!
  * After further consultation of the Documentation regarding [QPSK](https://wiki.gnuradio.org/index.php?title=QPSK_Mod_and_Demod) stage 6 is quite interesting.
  * This step includes retrieving as I was doing previously, but it involves decoding the signal which is necessary to ensure the correct data is being received. 
  * Quote from the docs- "The flowgraph uses the [Differential Decoder](https://wiki.gnuradio.org/index.php?title=Differential_Decoder) to translate the differential coded symbols back to their original symbols due to the phase transitions, not the absolute phase itself. But even out of here, our symbols are not exactly right. This is the hardest part about demodulation."
  * Luckily, the author did provide a solution to the symbol mismatch and discusses how to synchronize them.
  * Following his format for the flowchart, I will have to modify it in a way that the HackRF is the one receiving the signal and not a virtual source.

![image](https://github.com/user-attachments/assets/f2562e68-b396-4c67-8ae2-6b4d765f2b5e)
 * So far, it looks like we got retrieval on the HackRF! However, now that it is connected to the free space instead of the virtual signal, we need to see if it can connect to the other HackRF once transmitting.
![image](https://github.com/user-attachments/assets/051407c0-275a-4f54-9cab-b18643abfd1c)
 * Another screenshot of this in action! Clearly not working, but we shall see when the two communicate with each other.
 * Retrieve
![image](https://github.com/user-attachments/assets/2caaa24d-60e1-4a59-8bbb-d72b8f7cc597)

 * Transmit

![image](https://github.com/user-attachments/assets/0ddf57af-54d0-4f4d-bb64-abffed1c1f1c)


#### 11/26/2024
* Fixed SRS based on feedback

#### 12/3/2024
* Recorded my portion of the video 

#### 12/4/2024
* Started and finished test plan

#### 12/5/2024
* Presented to WIDE lab and in LB Atrium

#### 1/09/2025
* Went over new SRS section

#### 1/14/2025
* Worked on receiving on SDR2's Flowchart.
* Worked on new SRS Section Public Safety.

#### 1/15/2025
* Found some sites that suggest what can be done for decoding video through the SDRs
* [Source 1](https://www.rtl-sdr.com/decoding-5ghz-ntsc-video-from-drones-with-a-hackrf-dragonos-and-sigdigger/)
** This provides some context to what can be done for decoding video from a drone.
* [Source 2](https://www.youtube.com/watch?v=z8DMFo4atnM) 
** Good video giving insight into how video data can be transmitted by either ATSC (Digital Video) or NTSC (Analog Video)
** It is likely that we will need to do the Live ATSC broadcast as seen in part 4 of the video.

#### 1/21/2025
* Tested sending and receiving on SDRs 
* Revised flowcharts on GNU Radio

#### 1/26/2025
* Attempting to revise the receiving flowchart as there are some issues.
* When testing, we encountered an issue where the SDRs were drifting to one corner of the unit circle (was seemingly random.
* To hopefully fix this issue, I believe that the loop bandwidth should be modified. It is currently at 62.8m (default from documentation). Therefore, the correction should be to increase this number to about 100m 200m or further until we get a better signal.
* When applying this change, I should modify both the Symbol Sync and Costas Loop's loop Bandwidth. Perhaps I can make it a GUI slider? Will see how simple that is to implement. 
* Another thing to check could be the frequency offset between the HackRFs.
* LO Stability could be another factor causing the issue. An external clock could be used to synchronize the HackRFs.
* RX and TX gains should also be verified on the HackRFs to make sure the signals are strong enough to recover. 
* Screenshot of modified flowchart before testing on Tuesday:
![image](https://github.com/user-attachments/assets/4e94605e-e7d0-4d45-b952-82836ae3c8ea)

#### 1/27/2025
* Good reference for when using GStreamer to transmit video. [Link](https://www.youtube.com/watch?v=tv1Mm7q_GlE&ab_channel=PyramidTech)
#### 1/28/2025
* Worked on SDR receiving flow chart
* Updated SDR 
* Make requirements for video transmission
#### 1/30/2025
* Worked on the SDR flowcharts to edit errors
#### 2/4/2025
* Consulted with Dr. Pekoz on some SDR questions and errors
#### 2/6/2025
* Worked on fixing the problems using Dr. Pekoz's suggestions and advice
* Tested SDRs using a spectrum analyzer
* After using the spectrum analyzer, we found that the SDRS were transmitting at about -50dBm.
* When increasing the VGA Gain on the transmitter to its max (47dB), we were able to increase the transmission to about -25dBm while having a 20dB attenuator attached on the receiving side.
* The SDRs now communicate with each other. but continued debugging is necessary to ensure the right signal is being received. 
![image](https://github.com/user-attachments/assets/a5fc18df-be9f-412d-bf56-80e25ee43b97)

#### 2/11/2025
* Helped Peyton get the operating system (20.04 Ubuntu) on his machine so he could help with debugging the issue for receiving.
* Touched base to try to find the underlying issue with the communication between SDRs. Still unsure what the specific problem is, or which side of the communication is causing the incorrect response to be received.
#### 2/13/2025
* Guided Andres to get the correct version of gnuradio and the operating system (similar guide as with Peyton).
* Discussed with both of them what needs to be done regarding the SDR's communication success. OQPSK and DQPSK are some good suggestions, however, we should test if lower modulation schemes can work.
#### 2/18/2025
* We got access to another workflow application and gave some new backlog items for the next sprint. This includes: video transmission specifics, steps to debug the communication between SDRs.
* Continued my research on looking for potential issues for communication.
* I have some concerns, these being how the clocks may be configured on the HackRFs, so I will keep looking in HackRF tools to see if there is a way to get them to sync before starting the communication between SDRs.
#### 2/20/2025
* Played with the power values on the SDRs
* Better signal it seems but it isnt quite there.
Receive
![image](https://github.com/user-attachments/assets/2fede854-9bff-4479-9307-6c51b95a653a)
Transmit
![image](https://github.com/user-attachments/assets/01bbfb10-a22c-4cef-9c06-b51d76653822)
* Specific values: 
* Transmission VGA: 40
* Receive VGA: 40
* Receive IF: 30
#### 2/22/2025
* Did some research and made progress on making an OQPSK Transmission flowchart.
![image](https://github.com/user-attachments/assets/2887a029-6337-4c33-a63c-edd6705f8030)
In this, I am looking at replacing the old decimating filter with an RRC filter which I read online was better for this. Also added a delay (calculated by samples per symbol / 2) right before the filter.
* Will have to modify the receive side too.
![image](https://github.com/user-attachments/assets/16f64b1f-36ad-40eb-a103-0e1c5663a31e)
* Key changes here are: The addition of the RRC filter, damping factor slider, and removal of costas loop. 
* I am unsure if this is the correct way, but we shall test it and see if the costas loop is necessary.
* When doing the apsk research, I noticed that a block may need to be custom and added.
* steps i took to do this: 
* gr_modtool newmod mymodule
* cd gr-mymodule
* gr_modtool add -t general -l python my_block
* add_subdirectory(python/mymodule)
* Those commands allow me to make the blocks after coding a python file.

#### 03/12/2025

* Having issues getting dvbt to work in our favor. Another approach to do the same thing may already exist.
* Example code for Osmocom:
   cat output.ts | hackrf_transfer -f 474000000 -s 8000000 -a 1 -x 40
Where: 
-f 474000000 → Sets frequency 474 MHz.
-s 8000000 → Sets sample rate to 8 MHz.
-a 1 → Enables antenna amplifier.
-x 40 → Transmitter gain (adjust as needed).

* To receive: vlc dvb://frequency=474000

* If still does not work: Use FFmpeg to generate dvb-t transport stream
ffmpeg -i input_video.mp4 -c:v mpeg2video -b:v 2M -c:a mp2 -b:a 128k -f mpegts output.ts

Where:
-c:v mpeg2video → Encodes video in MPEG-2 (DVB-compatible).
-c:a mp2 → Encodes audio in MP2 format.
-b:v 2M → Sets bitrate to 2 Mbps.
-f mpegts → Forces MPEG Transport Stream format.

* transmit
dvbstream -f 474000 -bw 8 -m 64qam -cr 3_4 -gi 1_32 -t 8 output.ts
-f 474000 → Frequency 474 MHz (adjust for your SDR).
-bw 8 → 8 MHz bandwidth (DVB-T standard).
-m 64qam → Uses 64-QAM modulation.
-cr 3_4 → Code rate 3/4 (DVB-T FEC).
-gi 1_32 → Guard interval 1/32.
-t 8 → 8K transmission mode.

* Again, another approach may be needed that does not depend on this repository of gnuradio. For some reason it likely is deprecated and needs a version that matches it.


#### 03/15/2025
Continued with the above work, testing APSK modulation.

#### 03/18/2025
Assisted team members in installing GNURadio Extension gr-dvbs2rx. Fixed any build errors they may have had when installing.
* This extension will simplify the encoding/decoding and modulation process for video between the HackRFs.
* Also continued investigating QPSK errors.

#### 03/20/2025


#### 03/25/2025
* Verified ports with Andres to see how video transmission may work on one system.
* Went back to trying different flowcharts (QPSK without encoding/decoding).
* Reviewed a promising presentation that may include what we are looking for [Link](https://www.gnuradio.org/grcon/grcon18/presentations/GNU_Radio_Support_for_Real-time_Video_Streaming_over_a_DSA_Network/Debashri_DSA.pdf).

#### 03/27/2025
* Attempted to run the flowcharts and commands Andres made, encountered a block where I cannot install the Virtual Box expansion pack to allow for my webcam to be used on my version.
* Reviewed Andres' flowcharts as he made them and helped debug the issues encountered. This is the first step before attempting to do this with hardware. 

#### 04/01/2025
* Assisted in the development of the modulation schemes for the UDP transmission and receiving with Andres and Peyton. This is another step towards attempting to achieve this through hardware.

#### 04/03/2025
* Took some videos of the QPSK transmission and reception. This was just to keep a log of how it looked when activating the HackRFs.
* Reviewed with Andres further on how video transmission could be achieved (modulation and command debugging to make it faster).

#### 04/08/2025
* Hooked up the UDP stream to my developed QPSK flowcharts for transmission and reception. Did not quite work perhaps some more debugging?

#### 04/10/2025
* Met with the professor to find what could be a solution to our issue. He had suggested differing resolution from webcams could be causing issue when receiving the transmission.

#### 04/15/2025
* Tested with .ts file transmission, could not get it to work on my system. 

#### 04/17/2025
* Attempted single tone transmission and reception. Could not properly run this either.

#### 04/22/2025

* Updated the github page and branches to contain our changes. Also updated the wiki page to include instructions on how to run the simulated environment.
