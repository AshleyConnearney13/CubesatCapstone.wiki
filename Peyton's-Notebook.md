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
