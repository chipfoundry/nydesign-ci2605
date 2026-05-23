<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This sequential circuit works as the Q LED will match the input D when the enable (E) pin is on. If enable is not on, the Q led stay at its current state regardless of what D is. Q bar will always be the compliment of Q. All inputs/outputs are active high.

## How to test

Test by turning enable on and making sure Q matches D in on/off states. Then, when Q is both on/off, turn enable off and make sure that toggling D does not impact the state of Q. Also make sure that Q not is always the opposite of Q.

