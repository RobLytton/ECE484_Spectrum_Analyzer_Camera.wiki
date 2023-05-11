Welcome to the ECE484_Spectrum_Analyzer_Camera wiki!

# Introduction to Project
For our group project, we decided to create a Spectrum Analyzer Camera. After brainstorming the idea of an entertainment system, credit to group member Rob Lytton, we thought creating a LED matrix that responds to displaying (through a split screen) both the input of sampled .wav data and the detection of a photoresistor camera would be an interesting challenge. Please navigate further below to learn more information on the Spectrum Analyzer Camera.


**Spectrum Analyzer**
<p align="center">
  <img width="600"  src= https://user-images.githubusercontent.com/95442814/236980665-92f8ca60-6f73-459c-875f-695cb040414c.jpg>
</p>

**Spectrum Analyzer and Photoresistor Camera**
<p align="center">
  <img width="600"  src= https://user-images.githubusercontent.com/95442814/236979401-3bd22929-eb4c-4f98-bf4f-7fef45e98031.jpg>
</p>

**Here Are Links to Our Demo Videos**

**Photoresistor Camera Demo:** https://youtube.com/shorts/GQnKj7OS_XA?feature=share

**Photoresistor Camera & Spectrum Analyzer Demo:** https://youtu.be/xWWPARg5Cgk

**Sine Wave Demo:** https://youtube.com/shorts/ihAXpfjs3tY
# Proposal
Members - Rob Lytton, Alyssa Winn, Teddy Lea, and John Dahlquist

Our plan is to make a spectrum analyzer. 
This will preform the fourier transform and display the results to an array of LEDs.  We are planning for these LEDs to be multicolored from one end of the spectrum to the other to represent the different frequencies.

<p align="center">
  <img width="600" height="400" src= https://user-images.githubusercontent.com/95442814/225405335-9c833da3-c541-4728-874f-bafeebf9d219.png>
</p>
  
<p align="center">
  <img width="600" height="300" src= https://user-images.githubusercontent.com/95442814/225405623-d3ffba57-ff7c-4a81-aaff-b2ea86bff315.png>
</p>

**Initial Schematic:**

<p align="center">
  <img width="600" height="300" src= https://user-images.githubusercontent.com/92745408/226147521-e95f23dd-1a15-4b05-ae98-a41fe101e7a7.JPG>
</p>


We will use a python script to communicate over ethernet with the Arduino to send packets of the transform.

**Here Are Some Items We Researched that May Be Purchased:**

* Ethernet Module (W5500): https://www.amazon.com/gp/product/B07MYY7QW2/ref=as_li_qf_asin_il_tl?ie=UTF8&tag=misperry-20&creative=9325&linkCode=as2&creativeASIN=B07MYY7QW2&linkId=79ebbc9ffcb89f3e8ffc369f0427b16d

* Led Strips (WS2812B): https://www.amazon.com/dp/B01MG49QKD?psc=1&ref=ppx_yo2ov_dt_b_product_details

* OR LED Matrix (Adafruit): (Square, 607):
                           https://www.adafruit.com/product/607?gclid=Cj0KCQjw2cWgBhDYARIsALggUhohS2UZLo8eeu252DALdVTg090HjBv7XJ6a4XWzCzEilPn6AEBO9f4aAurgEALw_wcB
                           (Rectangle, 420): https://www.adafruit.com/product/420

-----------------------------------------

Extra:

If we get the base working in time we will add a photoresitor camera and act as a background.  The idea behind this one is that we would have a the scanned picture behind the spectrum analyzer showing both the analysis going on and the image behind it. 
https://petapixel.com/2019/05/20/i-built-a-kilopixel-camera-that-uses-a-single-photoresistor-for-portraits/

This kind of idea where the synthesizer is on top on a picture:
<p align="center">
  <img width="600" height="200" src= https://user-images.githubusercontent.com/95442814/225406496-231b97b7-3ce5-47a5-bd06-ada7c2e406a0.png>
</p>

# Design Process
At the beginning of our project, a Gantt chart was created by Teddy Lea to keep track of our progress throughout the semester. From these base steps we used the circular development method to create simple functional components, but then would add more complex features and combine them to make a more advanced working final product.

**Gantt Chart Link:**
https://docs.google.com/spreadsheets/d/1ziDX36n272tjUZuWf0g_6wUvSxBMxqEIyeiouTYo8yE/edit?usp=sharing

**Initial:**
<p align="center">
   <img width="700" src= https://user-images.githubusercontent.com/95442814/226186899-f18150a0-e218-450a-abfc-f4ce78205d88.png>
</p>

**Final (Pre Demo/Submission):**
<p align="center">
   <img src= https://user-images.githubusercontent.com/95442814/236986928-020cbe04-7b9a-4c3f-b9ce-0441f0d27286.png>
</p>



# Components

**Ethernet Module**
<p align="center">
  <img width="600"  src="https://user-images.githubusercontent.com/95442814/236980846-16b8c444-4580-4d26-a3e0-31e5595bb5b6.jpg">
</p>

**Left Photoresistor Array (2x8)**
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/95442814/236980883-de1e7aa2-48f9-448e-9530-873b29dd1592.jpg">
</p>

**Right Photoresistor Array (2x8)**
<p align="center">
  <img width="600"  src="https://user-images.githubusercontent.com/95442814/236980866-49e1a1b2-df31-4b2a-bf97-2b76d9f6142c.jpg">
</p>

**Shift Registers**
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/95442814/236980901-43f6b72e-e6cf-4947-b424-bffadadffbe2.jpg">
</p>

**Shift Register Close-Up**
<p align="center">
  <img width="600"  src="https://user-images.githubusercontent.com/89352294/236730981-ac16b386-7144-412c-a42d-b7fe98f4766d.jpg">
</p>

**LED Matrix (32x64)**
<p align="center">
  <img width="600"  src="https://user-images.githubusercontent.com/95442814/236988826-77cbb353-ec95-483d-ba9b-db8db64c7c8e.jpg">
</p>

**Arduino Mega Board**
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/95442814/236980919-cb0d5de3-b998-46cd-a835-0d0bb33cd9ac.jpg">
</p>

**Power Supply (5V)**
<p align="center">
  <img width="600"  src="https://user-images.githubusercontent.com/95442814/236988876-df6b058e-7683-4903-a088-a558e9c78b79.jpg">
</p>

**Full Setup**
<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/89352294/236730609-75a2ceb3-1c65-43fa-9678-b7ec356aaea4.jpg">
</p>



# Arduino/Python Coding

Our Python code takes in an audio file and samples it in semi real time. It does this by sampling every 8th of a second. Then the program takes the fast Fourier transform (fft) of those samples and averages them into 64 samples it finds this by the formulas below. Next it sends the max value of that real time fft sample so the Arduino can normalize it. It then begins to send the 64 samples of that fft to the matrix and repeats this till the end of the song

Samples per fft = sampling rate / update rate
Number of averaged samples = Samples per fft / Matrix length

Our Arduino code puts each sample into the matrix and sends 2 different ready signals back to the master
-1 means it is ready for next fft
-2 means it is ready for the next sample
The code overlays a color spectrum over it

There is another section of our code that cycles through 2 analog shift registers and gets the values from a 
2x8 matrix of photoresistors and maps each photo resistor to a 4x4 square at the bottom of our led matrix

# Issues Encountered

While working through the project, we ran into a few problems. Below is a bullet point list of issues we came across.

          * Not enough Analog ports for all 32 photoresistors.
                  - Fix: Purchased a couple shift registers to turn 4 into 16 usable ports.
          * LED Matrix displaying data incorrectly (and sometimes updating too slow).
                  - Fix: Read through the Adafruit library to understand premade commands better.
          * Photoresistors not reading correctly with shift register.
                  - Fix: Creating two separate variables for each row of the breadboard.
                  - Fix: Soldering male headers into the holes of the registers.
          * Arduino 5V pin had a wire piece lodged into it, so we were unable to use that port.
                  - Fix: Implemented the use of an Arduino Mega, also giving us extra ports to use.
         

# Time Breakdown

While working through this project, we created an itemized list of all the parts used. We also kept a log of all the hours spent working on the project by each individual member of the group, to give a more realistic outlook on how long the project should take.

**Itemized List of Parts Required for the Spectrum Analyzer Camera:**
<p align="center">
  <img width="600" height="300" src="https://user-images.githubusercontent.com/89352294/236732509-19f5290e-5e36-4e47-98d8-718baaedd47c.png">
</p>

**Log of Teammate Work Hours:**

<p align="center">
  <img width="400" height="200" src="https://user-images.githubusercontent.com/89352294/236976146-7fe9467e-f1af-41be-a619-c25558fcf7c6.png">
</p>

# References

* https://petapixel.com/2019/05/20/i-built-a-kilopixel-camera-that-uses-a-single-photoresistor-for-portraits/

* https://projecthub.arduino.cc/shajeeb/924af5cb-be01-44d6-888d-200c54188e9b