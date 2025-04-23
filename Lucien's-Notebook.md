# Engineering Notebook

You can provide a link to a word doc, google doc, or record our progress right on this page. (Please change and add link or paste images to Log if you are using other applications/software).

## Log:

#### 10/8/2024
* Completed anchoic chamber link budget for testing setup
* Feasibility study of upconverter LO chain for downconverter, need to change second cascaded amplifier

#### 10/12/2024
![image](https://github.com/user-attachments/assets/51b1bdfc-a86b-4fbf-86c0-1791363bd97a)
* Created initial complete ideal simulation setup
* Worked on update presentation

#### 10/15/2024
* Helped with requirements for LNA, LO amplifier, and voltage regulator

#### 10/19/2024
* Simulated CPW transmission line losses for vital frequencies as a function of length

#### 10/22/2024
* Created workspace for revision control between hardware design members
* Made some revisions to the SRS

#### 10/24/2024
* Made some revisions and added to hardware section of SRS
* Helped select voltage regulator
* Investigated use of a 5 GHz surface mount oscillator with a x4 frequency multiplier for use in the upconverter

#### 11/5/2024
* Worked on small update presentation

#### 11/7/2024
* Sent dimensions of PC/104 form factor to Andres for edge cuts of the PCB, modification will be made to the dimensions to fit inside the WiDE Lab's current CubeSat Model.

#### 11/14/2024
* Analyzed how both upconverter and downconverter link will be tested in the WiDE Lab's Anchoic chamber, came up with a strategy that will require 3D printed mounts and Bias Tees for supplying power to the downconverter.
* Started the process of getting components ordered through Dr. Rojas, he told me to "remind him later"

#### 11/19/2024
* Worked on KiCAD schematic of Voltage Regulator circuit, ran into issues since we can not use vias in our design, and DC lines must go across CPWs. Looking into manufacturing either a multi-layer PCB or running simulations in HFSS to see the coupling between the CPW and the DC bias line.
* Worked on SDD
* After confirmation from Dr. Rojas, I emailed Blake to order our components and shipping estimates them to arrive on Friday

#### 11/21/2024
* Worked on editing poster content and updating figures
* Worked on SRS
* Digikey components arrived, still waiting on Marki-Microwave Components

#### 12/3/2024
* Worked on video presentation slides and recording
* Marki-Microwave components arrived during Thanksgiving Break, not enough time left in the semester to get the board manufactured, especially if shifting to a multi-layer or single layer PCB design.

#### 12/5/2024
* Presented poster in the WiDE Lab and LB Atrium
* Worked on Test Plan test cases

#### 1/14/2025
Set up KiCAD with Andres' DXF file

#### 1/16/2025
Figured out how we will be doing VIAs on a low thickness substrate at 0.51mm
We will be using conductive epoxy to fill the vias before assembly

#### 1/21/2025
Started assembling the layout in KiCAD, figuring out where the large LO will go on the board

#### 1/23/2025
More work on the KiCAD Layout, added coax connectors and finalized placement of components

#### 1/28/2025
Worked on SRS

#### 1/30/2025
Finished work on SRS, found issue with KiCAD layout where we need more DC components for the amplifiers. We found the new components we need to make the amplifiers work.

#### 2/4/2025 - 2/6/2025
Medical complication, couldn't work on senior design this week

#### 2/11/2025
Discussed SDR with teammates, added DC component footprints to KiCAD and changed a surface mount coax connector to a board edge connector.

#### 2/13/2025
Fixed Ubuntu install and installed GNURadio, did research into QPSK SDR transmission and receiving to help with the software team.

#### 2/16/2025
Made significant progress on the KiCAD layout, finalized CPWs and created DC component circuitry. Shrunk PCB size and decided to mount the large LO on the bottom of the PCB.

#### 2/18/2025
Discussed solutions to fix GNURadio/HackRF with teammates.

#### 2/20/2025
Finalized KiCAD layout with copper fill to realize CPWs. After component size confirmation once they arrive I will manufacture it in the LPKF and do the VIA process, hopefully next week on Tuesday or Thursday.

![image](https://github.com/user-attachments/assets/3580fbb3-42f9-404a-adc9-672adcadb627)
![image](https://github.com/user-attachments/assets/2e2794cd-2161-477e-ab6c-230ae3ccc993)

#### 2/23/2025
Manufacturing board on LPKF in the WiDE Lab, LPKF causing significant issues with copper removal and I can't seem to get the parameters right to manufacture properly, I will keep working on it.

#### 2/25/2025
Still attempting to manufacture the board, created a material characterization file that I've been running and changing parameters such as the hatch passes, contour cutout, and rubout speed. Making progress where some copper gets removed but not much.

#### 2/27/2025
Still having issues, I cleaned out the filter and the tube of all the copper shaving to see if that would cause an issue. I also started adjusting the material height to see if that would affect the laser focus which could cause issues. After all these changes it still isn't working, next week I will try adjusting the speed of the hatch passes and see if that will separate the copper from the substrate.

#### 3/4/2025
Got the material characterization correct and copper was almost completely removed, then I ran the full PCB to attempt to get it manufactured. Output wasn't wonderful, I thought I would be able to use a razorblade to remove most of the copper but some of the copper was still stuck on. I will try to finish up the material characterization to make it as good as possible either on Thursday or right after spring break.

#### 3/6/2025
Worked on SDD, made suggestions and changes for submission tonight.

#### 3/18/2025
This morning I finally got the LPKF to remove copper properly, but ran out of time to manufacture the full board. 

#### 3/20/2025
I finally got the whole board cut out, a lot more post processing will be needed to remove all the copper. I started with a razorblade under a microscope, but wasn't able to finish in time. Will finish it next week.

![image](https://github.com/user-attachments/assets/812f963a-c6b9-4fc5-a504-c79b958f4121)

#### 3/25/2025
Did a lot of post processing removing copper, finish removing all the copper so the board looks good.

#### 3/27/2025
I had an appointment so I could not work on senior design today.

#### 4/1/2025
Assembled vias by drilling 0.8mm holes into the PCB in the via locations, then filling the holes with CB028 silver conductive paste with a needle. It cured in the oven at 160 degrees C for an hour. Vias came out perfectly, way better than when I manufactured the upconverter using regular solder.

![image](https://github.com/user-attachments/assets/284d2383-cd9c-4f29-8ddf-1e6c856dbb1c)

#### 4/3/2025
Created a polymide stencil to use to spread solder paste on the PCB for assembling the surface mount components. I did the full process for dispensing the paste but the board was too flimsy and the thickness of the polymide was too high for the incredibly small pins on these RF components. I think I will use a needle to place the solder paste on the pins under a microscope, but I don't have enough time to do that today.

![image](https://github.com/user-attachments/assets/d6de6c8d-2e0b-4a2f-a769-c81a8cf84407)

#### 4/6/2025
I work on and finished the needle solder paste placement under the WiDE Lab's high zoom microscope today, I used a thumbtack rather than a needle because it was easier on my hands. This took a long time, I started at 12:30 before class started and I worked until well after 3:30 to get all the solder paste on the board. I'll put the board in the fridge for now and tomorrow I'll start assembling to components to get the board completely finalized tomorrow.

![image](https://github.com/user-attachments/assets/62341c96-b45b-4813-8ef9-0e0f6152b26d)
![image](https://github.com/user-attachments/assets/9ca7ded6-bbe8-4414-9cf2-6d74f19ab86a)

#### 4/7/2025 (Wednesday)
Figured out the 24 GHz amp on the antenna input was never ordered due to a communication error last semester, so I need to do the whole thing again to work without the amp.

#### 4/8/2025
Finished the design of the new board without the amp in KiCAD, generated all files for the LPKF to start manufacturing it again

#### 4/9/2025
Started at 3pm, cut out the PCB on the LPKF, post processed it with a razor blade, assembled the vias with CB028 conductive paste and cooked in oven, placed solder paste on pads with needle, started assembling components until I realized that the footprint of the 20 GHz filter was wrong and unfixable and another board would have to be made, fixed the design in KiCAD, cut it out of the LPKF, did post processing, assembled vias with the CB028 conductive paste and put it in the oven to cook, left the WiDE Lab at 5 am on the 10th.

#### 4/10/2025
Used a needle to place the solder paste, assembled components onto board, soldered COAX connectors and soldered wires in the final model, assembled with Peyton's 3D printed mount at 2:15 pm during class.

![image](https://github.com/user-attachments/assets/8c04364d-465d-40f6-af94-e13c61f93238)

#### 4/15/2025
I thought I would be able to test the downconverter board easily by having the signal generator output a 24.2 GHz signal into the antenna input of the downconverter, then read the output frequency on the spectrum analyzer. Unfortunately, the signal generator in the WiDE Lab only goes up to 20 GHz, so we will need to find another solution. After talking to some lab members, I found out we can use the VNA to output a signal at that frequency, so I will work on doing that tomorrow.

#### 4/16/2025
Tested the completed downconverter board by hooking up the output to the spectrum analyzer, the 24.2 GHz input into the VNA set to output at that frequency, and attached the 10 GHz PLL oscillator source to the LO input of the downconverter. Powered with 5V, we see an output generated at 4.2 GHz and at -19.12 dBm. This is a really good number as it is a better output power than we thought it would be without the input amplifier. There is only one small harmonic generated and it is outside the operational range of the SDR so the SDR won't see the signal.

![image](https://github.com/user-attachments/assets/e3d63701-7079-43e7-89f4-78843ff0bb1d)

#### 4/17/2025
Worked on installing all GNU Radio tools and an OSMOCOM source to try to get the SDRs working for the demo since it has not been figured out yet. The plan is to do an AM audio transmission at 24.2 GHz because for some reason QPSK isn't working at that frequency. It seems the HACKRF One is having issues outputting a reasonable power at the frequency at a reasonable noise level, so there is too much noise to get coherent transmission with these SDRs. I also helped with the poster today.

#### 4/18/2025
I've been working on the SDRs for a few hours, I first tried to do QPSK transmission but that still wouldn't work. I swapped to outputting a single tone and was able to see that appear on the spectrum analyzer but it was really low power. I started turning up the output power until the SNR was around 20 dB, then I tried to modulate an audio tone of the Super Mario Theme. Still wasn't coming through, I'll work on it more this weekend.

#### 4/20/2025
I finally got the SDRs to transmit and receive the Mario theme at 4.2 GHz through wire between the SDRs. The audio quality is really poor most likely due to the noise of the SDRs at that frequency. I then connected the whole system together with the upconverter testbed and downconverter, and I used a coaxial cable instead of the 24 GHz horn antennas since I was not in the anechoic chamber. There was some more noise on top of the Mario Theme, but it was still discernable when transmitting at 24.2 GHz. Early this week I'll work on transmitting a tone in the anechoic chamber to show free space transmission.

#### 4/21/2025
Finished editing poster for submission and included more figures for testing and manufacturing of the downconveter. Worked to fix the GNU Radio flowchart for AM transmission, and set up the anechoic chamber for the testing of the full system. Worked with Andres to try to see if we could figure out the QPSK flowchart by significantly increasing the gain of the HACKRF Ones since we determined the output power was a lot lower than we thought it was. We weren't able to get it to work over cable again, and we determined this was due to the high noise generated by the HACKRF ones that was causing issues with coherent signal reception.

#### 4/22/2025
Was able to get a tone to transmit over free space at 24.2 GHz in the anechoic chamber. I took a video for our 10 minute video. We are able to adjust the frequency of the tone that is transmitted at 24.2 GHz. The audio quality is poor again due to the extra noise generated by the whole system. Also, to make sure we were not picking up leakage of the downconverter and upconverter, we put a piece of anechoic chamber foam between the two which didn't affect the signal quality.

``#### MM/DD/YYYY`` Is what you can write to make the date appear as above follow it with
``*`` to add bullet points to what you completed.
