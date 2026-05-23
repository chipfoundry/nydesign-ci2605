<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Takes inputs A, B, and C-IN for chips (2 XOR, 2 AND, 1 OR) and outputs C-OUT and SUM

## How to test

use switches to test inputs and correct outputs:
Input A | Input B | Input C-IN | Output SUM | Output C-OUT
--------|---------|------------|------------|-------------
   0    |    0    |      0     |     0      |     0
   0    |    0    |      1     |     1      |     0
   0    |    1    |      0     |     1      |     0
   0    |    1    |      1     |     0      |     1
   1    |    0    |      0     |     1      |     0
   1    |    0    |      1     |     0      |     1
   1    |    1    |      0     |     0      |     1
   1    |    1    |      1     |     1      |     1
   


## External hardware

2 LEDs, 3 buttons
