# Controlling Spectral Bias: A Fourier Perspective on Neural Network Learning

BSc Mathematics dissertation by Jasper Long, Durham University, May 2026. Supervised by Dr Katie Gittins and Dr Wilhelm Klingenberg.

Neural networks tend to learn smooth, low-frequency structure before fine detail - an effect called spectral bias. This project measures spectral bias with Fourier analysis, explains the theory of it using the neural tangent kernel and tests whether using Fourier feature mapping in training reduces it.

In the 1D experiment, high-frequency error was still about 153 times larger than low-frequency error after 70,000 epochs. On a 64 x 64 image, a network with Fourier features brought the error in all three frequency bands close to zero within 250 training steps.

The full dissertation is in `Controlling Spectral Bias.pdf`. The experiment code is not included.
