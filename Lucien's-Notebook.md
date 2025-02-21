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


``#### MM/DD/YYYY`` Is what you can write to make the date appear as above follow it with
``*`` to add bullet points to what you completed.
