# Engineering Notebook

You can provide a link to a word doc, google doc, or record our progress right on this page. (Please change and add link or paste images to Log if you are using other applications/software). 

## Log:

#### 10/01/2024
* Set up GNU Radio software and worked on creating Jira backlog
#### 10/03/2024
* Worked with SDR software to connect SDR to Computer

{hurricane}

#### 10/13/2024
* Finished reviewing GNU Radio Coding Documentation.
#### 10/15/2023
* Worked on SDR
* Updated firmware on second SDR
* Looked at constellation designs
* Planned for next sprint
#### 10/22/2024
* Worked on GNU Radio
* Tested flow graph 
* Researched how to receive a frequency on the SDR 
#### 10/23/2024
* Met with software members of the group to work on SRS sections
#### 10/24/2024
* Worked with transmitting the SDR
* familiarize more with pyQT and GNU Radio Companion
* Successfully received from the SDR 
* Viewed Frequency and Relative Gain on Fast Fourier Transmitting (FFT) plot

![image](https://github.com/user-attachments/assets/f22a179f-e313-4612-9465-072eb1700eb2)

#### 10/25/2024
* Began use-case diagram
* Completed context diagram (DFD level 0) and began level 1
* Began class diagram

#### 10/31/2024
* Worked on flow chart on GNU Radio
#### 11/5/2024
* Worked on SDS Document
* Practiced transmitting random 24-bit sequences on SDR through GNU Radio
* Make decisions about GUI 
#### 11/06/2024
* Investigating BPSK
#### 11/07/2024
* Presentation 
#### 11/12/2024
* Ran QPSK constellation
* Worked on transmission
#### 11/14/2024
* Talked about band pass filter to ensure that the sources receive the correct signals without loss of data or noise
#### 11/19/2024
* Created a to do list for the SDD
* Added to assigned sections of the SDD
#### 11/21/2024
* Finished up SDD 
#### 11/26/2024
* Fixed SRS based on feedback
#### 12/3/2024
* Recorded my portion of the video 
#### 12/4/2024
* Started and finished test plan
#### 12/5/2024
* Presented to WIDE lab and in LB Atrium, worked on the receiving side of SDR. Edited test plan. 
#### 12/8/2024 - 1/8/2025
* Winter break
#### 1/9/2025
* Met in IC and added to sprint 1 backlog/began sprint
#### 1/14/2025
* Worked on SRS section 8.1 - 8.5 
* Researched converting video to bitstream readable for SDRs
* Planned receiving for SDR test for this Thursday 
#### 1/16/2025
* Finished SRS sections
* Researched webcam transmission with SDRs
* Prepared to receive on SDR
#### 1/21/2025
* Connected both SDRs
* Corrected receiving flowchart on the second computer
* Researched video transmission with correct bitstream rate
#### 1/23/25
* Troubleshooting receiving SDR flowchart with Costas loop 
#### 1/28/2025
* Worked on SDR receiving flow chart
* Updated SDR 
* Make requirements for video transmission
#### 1/30/2025
* Worked on SDR flowchart and did some testing
#### 2/4/2025
* Meeting with Pekoz
#### 2/6/2025
* Retested SDRs to ensure they were working correctly with a spectrum analyzer
* Worked with Lucien Peyton and Andres for help with evaluating GNU Radio Block variables
* Investigated phase bandwidth 
* Transmitted and received and attempted to fix noise
* When increasing the VGA Gain on the transmitter to its max (47dB), we were able to increase the transmission to about -25dBm while having a 20dB attenuator attached on the receiving side.
* The SDRs now communicate with each other. but continued debugging is necessary to ensure the right signal is being received.
#### 2/11/2025
* Worked on altering the flowcharts to work with the SDR communication
#### 2/13/2025
* More testing with SDR communication
* discussed backlogs 
#### 2/18/2025
* FInalized backlog items and transferred from JIra to scrumwise
#### 2/20/2025
* Finished documentation 
* playing with SDR signals
* research 8apsk, and other demodulation types
#### 2/25/2025
* began working on a custom gnu radio block for amplitude phase shift keying
#### 2/27/2025
* finished making the 8apsk transmission flowchart
* worked on creating a 8apsk receiving flowchart
#### 3/4/2025
* Worked on RX 8APSK receiving flowchart.
* Focused on defining symbol mapping and demodulator block structure in GNU Radio.
* Began mapping expected input-output behavior to help with debugging later stages.
#### 3/6/2025
* Continued working on RX 8APSK.
* Debugged symbol decoding inconsistencies; realized phase ambiguity was causing symbol misalignment.
* Investigated constellation sync and began testing with a known input stream to validate decoding.
#### 3/18/2025
* Continued refining RX 8APSK demodulator.
* Verified symbol-to-bit mapping accuracy by comparing output against expected bitstreams.
* Checked timing synchronization and confirmed that incorrect timing recovery was still introducing errors.
#### 3/25/2025
* Casey and I completed RX 8APSK flowchart.
* Flowchart finalized with updated stages: pre-processing, timing recovery, carrier recovery, symbol decoding, and output validation.
* Sent flowchart to Micah for feedback/testing in simulated environment.
#### 3/27/2025
* Executed functional tests from the test plan document.
* Verified signal reception under normal and noisy conditions.
* Logged results including symbol error rate and mrore
#### 4/1/2025
* Continued executing tests per finalized test plan.
* Measured packet error rates and monitored buffer overflows.
* Confirmed test coverage for RX path; began prepping test log and document for final submission.
#### 4/3/2025
* Began working on video transmissions over SDR.
* Used a simulated video stream (compressed format) to test transmission and reception over QPSK.
* Debugging started from SDR simulation backward: found that latency and quality issues stemmed from incorrect buffer sizes and packet timing mismatch.
* Noted packet loss due to mismatched sample rates between TX and RX chains.
#### 4/8/2025
* Investigated packet fragmentation and its effect on video quality.
* Identified potential fixes: increasing FIFO buffer size, adjusting USRP sample rate
* Continued working on video transmissions
#### 4/10/2025
* Working on actual video transmissions
* Issue: Transmitting at 42.2 GHz, which is the max on the SDR, but it is transmitting 10 GHz lower. 
#### 4/15/2025
* Met with Olivia Li for advice on system. 
* Tx/Rx Flowchart: UDP Source: If not already set, try increasing the packet size to the MTU limit (~1472 bytes for UDP over Ethernet).
* Rolloff Factor: Consider lowering it (e.g., from 0.2 to 0.1 or 0.05) to reduce bandwidth usage, which might help with timing issues.
* Throttle Block: This block limits the flow rate. try removing it to see if performance improves.
* Working on poster 
#### 4/17/2025
* Decided to scale back to audio transmission, with QPSK as advised from TA Alejandro and a few professors.
#### 4/21/2025
* Group turned in final poster for printing
#### 4/22/2025
* Peer review
* Working on the 10-minute video
#### 4/27/2025
* Final poster presentation and demonstrations!