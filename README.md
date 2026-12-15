# Controlling Spectral Bias: A Fourier Perspective on Neural Network Learning

BSc Mathematics dissertation by Jasper Long, Durham University, May 2026. Supervised by Dr Katie Gittins and Dr Wilhelm Klingenberg.

Neural networks tend to learn smooth, low-frequency structure before fine detail. This project measures that effect with Fourier analysis, explains it using the neural tangent kernel and tests whether Fourier feature inputs reduce it.

In the 1D experiment, high-frequency error was still about 153 times larger than low-frequency error after 70,000 epochs. On a 64 x 64 image, a network with Fourier features brought the error in all three frequency bands close to zero within 250 training steps.

The full dissertation is in `Controlling_Spectral_Bias.pdf`. The experiment code is not included.
