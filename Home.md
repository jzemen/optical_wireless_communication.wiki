# Motivation
### Photophone

http://en.wikipedia.org/wiki/Photophone

###Volcanic Earthquake Timing Using Wireless Sensor Networks

http://www.cse.msu.edu/~glxing/docs/ipsn01-liu.pdf

# Project strategy

This project has several levels of complexity and is motivated by an ongoing applied research [1,2]. The project is split in two complementary strands (emitter and receiver) so you will collaborate closely with another pair of students.

On the basic level you will build an optical communication system where an input audio signal modulates intensity of a laser beam which is then detected by a light dependent resistor and converted back into an audio output. This part of the project requires only introductory electronics covered by the Y1 laboratory. (The following could be seen as bonus functionality.)

On the next level you will switch from analog to digital signal. You will build a circuit to interface between the laser emitter and GPIO pins (digital input/output) of a Raspberry Pi computer in order to emit a controlled sequence of laser pulses of constant intensity.

On the software level you will develop a simple algorithm to encode a few words in a sequence of laser pulses and send it using the emitter built earlier. This should require knowledge of Python scripting introduced by the first year computing course. Previous experience with the RPi.GPIO module handling the input/output pins might be advantageous.

Finally, you will have a chance to couple your emitter with a receiver built by your colleagues, transmit messages, and explore how the data transfer rate decreases with the distance between the emitter and receiver. The power of the laser will be limited to 5 mW but you may optimize the collimation of the beam or your encoding algorithm/script to maximize the transmission distance.

[1] Doniec, Marek, Michael Angermann, and Daniela Rus. "An end-to-end signal strength model for underwater optical communications." Oceanic Engineering, IEEE Journal of 38.4 (2013): 743-757.

[2] Baiden, Greg, Yassiah Bissiri, and Andrew Masoti. "Paving the way for a future underwater omni-directional wireless optical communication systems." Ocean Engineering 36.9 (2009): 633-640.
