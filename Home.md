## What is a rhodonea?
A rhodonea is a type of closed curve that resembles a flower, these curves were first studied by Guido Grandi, an Italian mathematician who also named them this way back in the 18th century. They can be described in polar coordinates with the equation r = cos(kθ), being k a constant that defines the shape of it.

## How can I install it?
This project only consists of a python3 file, therefore there's no installation required, but check in order to see if your machine has the required modules installed. For a step-by-step guide check the [readme](https://github.com/MiguelSanchezP/Rhodoneas/blob/master/README.md).

## What is the aim of the file?
The file mainly aims to plot a rhodonea after the user has specified the k, and does that through Cartesian coordinates and making use of the minimum angle possible, as shown in the [.pdf](https://github.com/MiguelSanchezP/Rhodoneas/blob/master/Angle%20to%20close%20a%20rhodonea%20curve.pdf) that contains the proof for the different scenarios that may be encountered. 

## What parameters can I modify?
* **k:** Obviously the value of k can be modified by the user in every time the program starts. Note that the file is going to behave as expected with integers or fractions, so instead of decimals use the fraction or an approximation of the number.
* **iterations:** The number of points computed from 0 to the angle closing the rhodonea. Note that the larger this number becomes the smoother the edges of the curve will look, but will also take additional time. 
* **make_animated:** Boolean that displays the animation or not, for computations where the process is meaningless, it is better to disable, as it will give the output in a little time.
* **fps:** Quantity of frames per second on the animation, it will reach a point where the computer will no longer able to compute it, and even though the user modifies the value, the outcome will still be the same. (Only on make_animated=True)
* **sleep_seconds:** Time that the rhodonea will be stopped after it has been completely plotted. (Only on make_animated=True)
* **colour:** Variable that specifies the colour of the output curve.

## How is the angle to close the rhodonea calculated?
In little words it is calculated following a simple algorithm that states if both numerator and denominator of k are odd the angle is going to be the denominator times pi. If numerator and denominator are even and odd or viceversa, then the angle becomes the denominator times two times pi. For further information and/or proofs take a look at the [.pdf](https://github.com/MiguelSanchezP/Rhodoneas/blob/master/Angle%20to%20close%20a%20rhodonea%20curve.pdf) present in the project.

## The rhodonea isn't plotting correctly, why is this happening?
It can be happened because of one of the reasons listed below:
* If the rhodonea is plotted like a lot of straight lines that are oscillating over the same point, in this case, the iterations should be increased.
* If the rhodonea is plotted smoothly, but seems incomplete or it isn't closed (note that a minimal gap at the end of the plotting can be normal). The fix to this issue could be done by changing the way of input k, instead of introducing _2.85_, write _57/20_.
* If the rhodonea is plotting really slowly, consider turning off the animation or lowering the iterations.