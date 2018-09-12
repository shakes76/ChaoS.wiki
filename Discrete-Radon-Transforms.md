In this project and repository, you will find code and algorithms for the discrete Radon transform (DRT), sometimes also referred to as the finite Radon transform (FRT or FRAT), and its fast version. In what follows, I will try and summarise the algorithms to best understand the mathematics involved.

## Introduction
The Radon transform (RT) is an important mathematical concept used to make devices such as computed tomography (CT) and magnetic resonance imaging (MRI) scanners possible. In fact, the field of tomography is largely made possible by this transform, since it is defined as [the field of recovering a object from its projected views](https://en.wikipedia.org/wiki/Tomography). Simply put, the RT is a set of projected views of a function, where the view is generated from a penetrating ray that sums the density of 'material' encountered. For the case of x-rays, the x-ray 'sum' is the attenuation caused by its interaction with different densities of matter of the specimen.

## Slice Theorem
The reconstruction of the RT, i.e. the process of recovering the 2D function f from its 1D projections, utilises an important property of the 2D Fourier transform (FT). The property is know as the slice theorem (or central projection theorem) and it states that the (FT of the) projection of f (at angle theta) is actually a slice of the 2D FT (at angle theta + 90 degrees). The figure below shows an example function f and a projection on the left with its corresponding FT and the slice on the right. 

[[https://github.com/shakes76/ChaoS/blob/master/figs/fst.png]]

This means that placing a number of slices at different angles slowly fills 2D FT space. If an very large number (theoretically an infinite number) is placed into 2D FT, the space should filled up and the function f recovered directly via the 2D inverse FT.

## Discrete Slice Theorem
In much the same way the FT has a slice theorem as above, the discrete Fourier transform (DFT) has an equivalent theorem called the discrete Fourier slice theorem (FST). However, just as discretising and band-limiting the FT results in a periodic discrete Fourier space, the same occurs for the slice theorem. The discrete FST states that the (DFT of the) discrete periodic projection of a band-limited function f is actually a discrete periodic slice of the 2D DFT. This may seem complicated, but it merely means that we have periodic boundary conditions in our space/image. The DRT is simply the set of discrete periodic projections analogous to the convention RT. Most importantly though, the discrete nature means that we no longer require infinite number of projections anymore, we only need a finite number, which ends up drastically simplifying things! A schematic of how the fast version of the DRT can be computed is given below. The functions implementing this transform can be found in `frt `and `ifrt `of the [radon module](https://github.com/shakes76/ChaoS/blob/master/finitetransform/radon.py).

[[https://github.com/shakes76/ChaoS/blob/master/figs/flowchart_dfst.png]]

## Further reading
Group theoretic formulation of the DRT
```
Matúš, F. & Flusser, J. Image Representation via a Finite Radon Transform Pattern Analysis and Machine Intelligence, IEEE Transactions on, 1993, 15, 996-1006
```
Circulant formulation of the DRT
```
Chandra, S. S. & Svalbe, I. Exact image representation via a number-theoretic Radon transform IET Computer Vision, 2014, 8, 338-346
```
Generalisation of the DRT to 2^n image sizes
```
Hsung, TaiChiu.; Lun, D. P.K. & Siu, Wan-Chi. The discrete periodic Radon transform Signal Processing, IEEE Transactions on, 1996, 44, 2651-2657
```
Other formulations:
In Russian
```
Article (Grigoryan1986) Grigoryan, A. M. New algorithms for calculating the discrete Fourier transforms J. Vichislit. Matem. i Mat. Fiziki, 1986, 25, 1407-1412
```
```
Gertner, I. A new efficient algorithm to compute the two-dimensional discrete Fourier transform Acoustics, Speech and Signal Processing, IEEE Transactions on, 1988, 36, 1036-105
```
