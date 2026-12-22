# Smart-Campus-And-abuilding
SMART HALL MONITORING SYSTEM
A MINI PROJECT REPORT
THEME – 1
SMART CAMPUS AND BUILDINGS
Submitted by
LAKSHANA PRANIKA N P (26EC147)
HARISH KISHORE M (26EC089)
SHAKTHI SADHANA P (26IT149)
PRITHIVIKA G (26IT119)
SHAMPRASATH P (26CS350)
TEAM INFRANOVA
BACHELOR OF ENGINEERING
ELECTRONICS AND COMMUNICATION ENGINEERING / INTERDISCIPLINARY MINI PROJECT
KPR INSTITUTE OF ENGINEERING AND TECHNOLOGY
(AUTONOMOUS)
ARASUR, COIMBATORE – 641 407
ACADEMIC YEAR 2026–2030BONAFIDE CERTIFICATE
Certified that this mini project report titled “SMART HALL MONITORING SYSTEM” is the
bonafide work of Lakshana Pranika N P (26EC147), Harish Kishore M (26EC089),
Shakthi Sadhana P (26IT149), Prithivika G (26IT119) and Shamprasath P (26CS350),
students of KPR Institute of Engineering and Technology, carried out as part of their
academic mini project work.
The project demonstrates an ESP32-based people-counting prototype using infrared sensing
and a 16×2 I2C LCD display under Theme 1 – Smart Campus and Buildings.
SIGNATURE
Dr. Kanmani S
HEAD OF THE DEPARTMENT
Department of General Engineering
KPR Institute of Engineering and Technology,
Arasur, Coimbatore – 641 407.
SIGNATURE
Dr. Sathish Jamesraj
FACULTY MENTOR
KPR Institute of Engineering and
Technology, Arasur, Coimbatore – 641 407.
Submitted for mini project evaluation conducted on: ........................................
Recommended for STRIDE Score: ........................................Place: KPR Institute of Engineering and Technology
Date: ....................................................
Name & Signature
SKILL OFFICER
ACKNOWLEDGMENT
We express our sincere gratitude to the management of KPR Institute of Engineering and
Technology for providing the facilities and an encouraging environment to carry out this mini
project.
We thank the Principal and the Head of the Department for their support. We are grateful to
our project guide and faculty members for their valuable suggestions and guidance throughout
the development of the Smart Hall Monitoring System.
We also thank our teammates, friends and family members for their cooperation and motivation
during the completion of this project.
TEAM INFRANOVASMART HALL MONITORING SYSTEM ii
ABSTRACT
The Smart Hall Monitoring System is an ESP32-based prototype designed to estimate the
number of people present in a hall. The system uses infrared (IR) obstacle sensing to detect
movement and a 16×2 Liquid Crystal Display (LCD) with an I2C interface to display the people
count.
The ESP32 reads the sensor signals and updates the count according to the programmed entry
and exit logic. When an entry event is detected, the count is increased. When an exit event is
detected, the count is decreased, subject to the program’s count conditions. The updated value
is shown on the LCD for easy local observation.
The prototype demonstrates the use of embedded systems, sensors and display interfacing in a
smart-campus application. The supplied photographs show the ESP32 development board, LCD
module, IR sensor module and Arduino IDE environment. The LCD photographs include sample
display readings of 12 and 56; these are demonstration readings and not accuracy
measurements.
The system is a basic people-counting prototype. It does not identify individuals, maintain
attendance records or provide a remote dashboard in its present form.
Keywords: ESP32, IR sensor, people counting, I2C LCD, smart campus, embedded system.SMART HALL MONITORING SYSTEM iii
TABLE OF CONTENTS
CHAPTER NO. / PARTICULARS PAGE NO.
ACKNOWLEDGMENT ii
ABSTRACT iii
LIST OF FIGURES v
LIST OF TABLES vi
LIST OF ABBREVIATIONS vii
CHAPTER 1 – INTRODUCTION 1
1.1 Objective 1
1.2 Overview of the Project 1
1.3 Direct Benefits 2
1.4 Indirect Benefits 2
1.5 Organization of the Report 2
CHAPTER 2 – REVIEW OF LITERATURE 3
2.1 Related Background 3
2.2 Sensing Technologies 3
2.3 Motivation and Problem Gap 3
CHAPTER 3 – SYSTEM IMPLEMENTATION 4
3.1 Proposed Solution 4
3.2 Technologies and Tools Used 4
3.3 Methodology / Workflow 5
3.4 Prototype Implementation 6
3.5 Circuit Connections 7
3.6 Program Logic 8
CHAPTER 4 – RESULTS 9
4.1 Prototype Results 9
4.2 Applications 10
4.3 Test Scenarios and Observations 10
4.4 Limitations 11
CHAPTER 5 – CONCLUSION AND FUTURE SCOPE 12
APPENDIX I – Firmware Excerpt 13
REFERENCES 14SMART HALL MONITORING SYSTEM iv
LIST OF FIGURES
FIGURE NO. / TITLE PAGE NO.
3.1 System architecture and workflow 5
3.2 Smart Hall prototype with ESP32, LCD and IR sensor 6
3.3 Arduino IDE and hardware arrangement 6
4.1 LCD showing a sample people count of 56 9
4.2 LCD showing a sample people count of 12 9SMART HALL MONITORING SYSTEM v
LIST OF TABLES
TABLE NO. / TITLE PAGE NO.
2.1 Comparison of sensing approaches 3
3.1 Components and tools used 4
3.2 ESP32 and LCD interface details 7
3.3 Program variables and functions 8
4.1 Test scenarios and expected observations 10
4.2 Advantages and limitations 11SMART HALL MONITORING SYSTEM vi
LIST OF ABBREVIATIONS
ABBREVIATION EXPANSION
ESP32 Espressif 32-bit microcontroller family
GPIO General-Purpose Input/Output
GND Ground
I2C Inter-Integrated Circuit
IDE Integrated Development Environment
IR Infrared
LCD Liquid Crystal Display
LED Light-Emitting Diode
USB Universal Serial Bus
VCC Supply voltage
Wi-Fi Wireless local network technologySMART HALL MONITORING SYSTEM vii
CHAPTER 1
INTRODUCTION
1.1 OBJECTIVE
The main objective of the Smart Hall Monitoring System is to provide a simple electronic
method to estimate the number of people present in a hall or room. The project uses IR sensors
to detect movement near entry and exit points, an ESP32 development board to process the
sensor signals, and an LCD to show the updated count.
1.2 OVERVIEW OF THE PROJECT
In educational institutions, halls, classrooms and laboratories may need a simple way to
monitor occupancy. Manual counting can be inconvenient when people enter and leave
frequently. A small embedded system can assist by detecting movement and updating a
displayed count.
The ESP32 acts as the main controller. The IR sensor module provides digital signals when
movement is detected. The controller applies the counting logic and sends the current value to
the 16×2 I2C LCD.
1.3 PROBLEM STATEMENT
Manual counting may lead to delays or missed counts when several people enter or leave a hall.
A compact, low-cost prototype is useful for demonstrating automatic movement detection and
local occupancy indication.SMART HALL MONITORING SYSTEM 1
CHAPTER 1
INTRODUCTION (CONTINUED)
1.4 SPECIFIC OBJECTIVES
• To detect movement at the monitored entry and exit points using IR sensor inputs.
• To use an ESP32 development board to read and process the sensor signals.
• To increase the people count for a valid entry event.
• To decrease the people count for a valid exit event, while preventing a negative count.
• To display the current count on a 16×2 I2C LCD.
• To demonstrate a practical smart-campus application of embedded electronics.
1.5 DIRECT BENEFITS
• Local display: the current people count can be viewed directly on the LCD.
• Automatic update: the controller updates the count when a valid sensor event is detected.
• Compact design: the prototype uses commonly available electronic modules.
• Learning value: the project demonstrates sensor interfacing and microcontroller
programming.
1.6 INDIRECT BENEFITS
The project provides a starting point for more advanced occupancy-monitoring systems in
classrooms, meeting rooms and laboratories. It also supports learning in embedded
programming, digital inputs, I2C communication and basic automation.
1.7 ORGANIZATION OF THE REPORT
Chapter 1 introduces the project. Chapter 2 reviews the sensing approach. Chapter 3 explains
the hardware, connections and program logic. Chapter 4 presents the available prototype
evidence and test scenarios. Chapter 5 gives the conclusion and future scope. Appendix I
contains a representative firmware excerpt.SMART HALL MONITORING SYSTEM 2
CHAPTER 2
REVIEW OF LITERATURE
2.1 RELATED BACKGROUND
People counting can be performed using different sensing methods, including infrared sensors,
ultrasonic sensors, cameras and other electronic sensing systems. A basic IR obstacle sensor
commonly contains an infrared emitter and receiver. It detects a nearby object by sensing a
change in reflected infrared light.
A microcontroller can read the digital output from the sensor and use it to trigger a
programmed action. In this project, the ESP32 reads the sensor state and updates the
people-count variable. The count is then sent to the LCD through an I2C interface.
2.2 ESP32-BASED EMBEDDED SYSTEM
The ESP32 development board provides digital input/output pins and processing capability for
embedded applications. It can read the sensor outputs, execute the counting program and
communicate with the LCD. The board is programmed using the Arduino IDE in an
Arduino-compatible C/C++ environment.
2.3 LCD INTERFACING
A 16×2 LCD can display two lines of text, with up to 16 character positions per line. The I2C
interface reduces the number of signal wires required for the display. The prototype uses an
LCD object configured with I2C address 0x27.SMART HALL MONITORING SYSTEM 3
CHAPTER 2
REVIEW OF LITERATURE (CONTINUED)
2.4 COMPARISON OF SENSING APPROACHES
Table 2.1 Comparison of sensing approaches
APPROACH STRENGTH CONSIDERATION
IR obstacle sensor Low-cost and simple movement
detection.
Detection depends on alignment, distance
and surrounding conditions.
Ultrasonic sensor Measures distance without contact. Echoes can vary with surface, angle and
environment.
Camera-based
counting
Can observe a wider scene. Requires image processing and raises
privacy considerations.
Manual counting No electronic hardware is required. Can be inconvenient and may be
inconsistent in busy spaces.
2.5 MOTIVATION AND PROBLEM GAP
A manual count is not automatically updated when people pass through a doorway. The
proposed prototype addresses this simple problem by combining IR sensing, embedded
processing and an LCD display. It is intended as an educational and laboratory-scale
demonstration, not as a certified building-safety or access-control system.
2.6 EMBEDDED COUNTING LOGIC
The controller monitors sensor inputs and updates the count when a valid event is detected.
Readiness flags help prevent repeated counting while a sensor remains active. A suitable
program should also prevent the count from becoming negative and should be tested with
different movement patterns.SMART HALL MONITORING SYSTEM 4
CHAPTER 3
SYSTEM IMPLEMENTATION
3.1 PROPOSED SOLUTION
The Smart Hall Monitoring System consists of three main parts: an IR sensing section, an
ESP32 controller and an LCD display. The sensor detects movement near the monitored point.
The ESP32 reads the digital signal, applies the entry/exit counting conditions and updates the
people-count value. The LCD displays the hall status and count.
3.2 TECHNOLOGIES AND TOOLS USED
Table 3.1 Components and tools used
COMPONENT / TOOL FUNCTION IN THE PROTOTYPE
ESP32 development board Reads sensor inputs and runs the counting program.
IR obstacle sensor module(s) Detects movement near the monitored point(s).
16×2 I2C LCD Displays the current people count and status.
Jumper wires Connect the controller, sensor module(s) and LCD.
USB cable / power source Powers and programs the ESP32 board.
Computer with Arduino IDE Used to write, compile and upload the program.
3.3 SYSTEM ARCHITECTURE
IR SENSOR(S) ESP32 CONTROLLER 16×2 I2C LCD
Movement detection Signal processing and counting
logic
People count and status
Figure 3.1 System architecture of the Smart Hall Monitoring SystemSMART HALL MONITORING SYSTEM 5
CHAPTER 3
SYSTEM IMPLEMENTATION (CONTINUED)
3.4 METHODOLOGY / WORKFLOW
STAGE DESCRIPTION
1. Power ON The ESP32 and connected modules receive power.
2. Initialize The controller initializes the I2C LCD and sensor input pins.
3. Read sensor The ESP32 continuously reads the digital state of the IR sensor input(s).
4. Detect event The program checks whether a valid entry or exit event has occurred.
5. Update count The people-count variable is increased or decreased according to the event.
6. Display The updated count is written to the 16×2 LCD.
7. Repeat The controller continues monitoring for the next movement event.
3.5 WORKING PRINCIPLE
When a person passes the monitored sensing point, the IR module changes its digital output.
The ESP32 detects this change and uses the programmed logic to identify the event. An entry
event increments the count. An exit event decrements the count if the count is greater than
zero. The LCD is refreshed to show the latest count.
The program uses readiness flags such as entryReady and exitReady to avoid counting the same
sensor activation repeatedly. Appropriate sensor placement and practical testing are important
for reliable operation.SMART HALL MONITORING SYSTEM 6
CHAPTER 3
PROTOTYPE IMPLEMENTATION
3.6 ASSEMBLED HARDWARE
The supplied photograph documents the Smart Hall prototype arranged on a work surface. The
visible hardware includes an ESP32 development board, a blue-backlit LCD module, an IR
sensor module, jumper wires and a laptop running the Arduino IDE. The image is included as
evidence of the physical prototype arrangement.
Figure 3.2 Smart Hall prototype with ESP32, LCD, IR sensor and Arduino IDE
The LCD is connected to the ESP32 through the I2C interface. The IR sensor module provides a
digital signal to the controller. The laptop is used to develop and upload the embedded
program.SMART HALL MONITORING SYSTEM 7
CHAPTER 3
PROTOTYPE IMPLEMENTATION (CONTINUED)
3.7 ARDUINO IDE AND HARDWARE ARRANGEMENT
The Arduino IDE photograph shows the Smart_Hall_Counter sketch with the Wire and
LiquidCrystal_I2C libraries, the LCD object configured at address 0x27, and the sensor pin
definitions. The visible code defines ENTRY_SENSOR as GPIO 27 and EXIT_SENSOR as GPIO
26.
Figure 3.3 Arduino IDE and hardware arrangement for the Smart Hall Counter
The photograph shows the project code and the connected hardware together. The complete
source code and the final physical wiring should be checked against the team’s working
program before submission. The photograph documents the visible setup but does not
independently verify every internal connection.SMART HALL MONITORING SYSTEM 8
CHAPTER 3
CIRCUIT CONNECTIONS
3.8 DOCUMENTED PIN CONFIGURATION
Table 3.2 ESP32 and LCD interface details
MODULE / SIGNAL DOCUMENTED
CONFIGURATION
PURPOSE
LCD object I2C address 0x27; 16 columns × 2
rows
Displays the hall status and people count.
I2C bus SDA/SCL through the ESP32 I2C
interface
Transfers display commands and
characters.
Entry sensor GPIO 27 (ENTRY_SENSOR) Input used by the entry detection logic.
Exit sensor GPIO 26 (EXIT_SENSOR) Input used by the exit detection logic.
USB connection USB cable to computer / power
source
Programming and power for the
development board.
3.9 WORKING OF THE CONNECTIONS
The ESP32 is the central controller. The IR sensor output is connected to a digital input pin.
The LCD communicates through the I2C bus, reducing the number of wires needed compared
with a parallel LCD connection. The common ground provides a shared electrical reference.
Verification note: the visible photographs show one IR sensor module. The program listing
defines separate entry and exit input pins. Confirm that both sensor modules and their
power/signal connections are present in the final hardware before claiming a fully
demonstrated two-sensor installation.SMART HALL MONITORING SYSTEM 9
CHAPTER 3
PROGRAM LOGIC
3.10 SOFTWARE
The prototype is programmed using the Arduino IDE in an Arduino-compatible C/C++
environment. The visible Smart_Hall_Counter sketch includes the Wire library for I2C
communication and the LiquidCrystal_I2C library for controlling the LCD.
Representative configuration visible in the supplied project photograph:
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(0x27, 16, 2);
#define ENTRY_SENSOR 27
#define EXIT_SENSOR 26
int peopleCount = 0;
bool entryReady = true;
bool exitReady = true;
The setup routine initializes the I2C bus and LCD, configures the sensor pins as inputs and
starts serial communication for debugging. The main loop reads the sensor states, updates the
count when a valid event is detected and refreshes the LCD.
The complete program should include input reset conditions and safeguards against repeated
triggers. The source excerpt above is a configuration reference taken from the visible
photograph; it is not a complete uploadable program.SMART HALL MONITORING SYSTEM 10
CHAPTER 4
RESULTS
4.1 PROTOTYPE RESULTS
The supplied photographs show the ESP32 controller, LCD and IR sensor module connected as
a laboratory prototype. The LCD displays sample people-count values. The following
photographs record two visible sample display readings.
Figure 4.1 LCD displaying a sample people count of 56
Figure 4.2 LCD displaying a sample people count of 12
The values 56 and 12 are sample readings visible in the photographs. They are not presented as
accuracy measurements or as the result of a controlled test.SMART HALL MONITORING SYSTEM 11
CHAPTER 4
RESULTS (CONTINUED)
4.2 TEST SCENARIOS AND OBSERVATIONS
Table 4.1 Suggested test scenarios and expected observations
TEST ACTION EXPECTED RESULT OBSERVED RESULT
1 One person passes the entry
sensing point.
Count increases by 1. To be recorded during testing.
2 One person passes the exit
sensing point.
Count decreases by 1. To be recorded during testing.
3 No movement near the sensor. Count remains unchanged. To be recorded during testing.
4 Exit event when count is zero. Count does not become
negative.
To be recorded during testing.
4.3 APPLICATIONS
• Estimating the number of people present in a small hall or room.
• Basic occupancy indication for classrooms, laboratories and meeting rooms.
• Demonstrating sensor-based automation in a smart-campus environment.
• Educational demonstration of ESP32, IR sensors and LCD interfacing.
The above are potential applications. The prototype requires appropriate placement and testing
for the intended doorway or hall.SMART HALL MONITORING SYSTEM 12
CHAPTER 5
CONCLUSION AND FUTURE SCOPE
5.1 ADVANTAGES
• Simple and compact prototype using commonly available electronic components.
• Displays the count locally in an easy-to-read format.
• Demonstrates practical sensor interfacing and embedded programming.
• Can be extended with wireless monitoring and data logging.
5.2 LIMITATIONS
• The count may become inaccurate if people pass together or are not detected correctly.
• Sensor alignment and surrounding light or reflective surfaces may affect detection.
• The count depends on correct sensor detection and program logic.
• The current prototype does not identify individuals or store attendance details.
5.3 CONCLUSION
The Smart Hall Monitoring System demonstrates a basic people-counting prototype using an
ESP32 development board, IR sensing and a 16×2 I2C LCD. The sensor input is processed by
the ESP32, and the people count is presented on the LCD for easy local monitoring. The project
provides practical experience in embedded-system design, sensor interfacing and display
control.
5.4 FUTURE SCOPE
• Add and verify separate entry and exit sensor modules for improved direction detection.
• Add a Wi-Fi dashboard to monitor occupancy remotely within a secured local network.
• Store time-stamped occupancy data for later analysis.
• Provide an alert when a configured hall capacity is reached.
• Improve detection when multiple people move together and perform repeated accuracy tests.SMART HALL MONITORING SYSTEM 13
APPENDIX I
FIRMWARE NOTES AND REFERENCES
A. PROGRAM VARIABLES
VARIABLE PURPOSE
peopleCount Stores the current people count.
entryReady Helps prevent repeated entry counting while the input remains active.
exitReady Helps prevent repeated exit counting while the input remains active.
ENTRY_SENSOR Defines the entry sensor input pin as GPIO 27.
EXIT_SENSOR Defines the exit sensor input pin as GPIO 26.
B. VALIDATION CHECKLIST
• Verify the I2C LCD address and confirm that both display lines work.
• Check the entry and exit sensor signals individually.
• Test one-person entry and exit events and record the displayed count.
• Test repeated sensor activation and confirm that one event is counted only once.
• Check that the count does not become negative.
• Record the date, test conditions and observed results before making performance claims.
REFERENCES
1. Espressif Systems, ESP32 Series Datasheet and Arduino-ESP32 documentation.
2. Arduino, Arduino IDE documentation.
3. LiquidCrystal_I2C library documentation for I2C LCD interfacing.
4. IR obstacle sensor module documentation supplied by the component manufacturer.
5. Team Infranova, Smart Hall Monitoring System prototype photographs and visible Arduino IDE code,
December 2026.
— TEAM INFRANOVA —SMART HALL MONITORING SYSTEM
.
