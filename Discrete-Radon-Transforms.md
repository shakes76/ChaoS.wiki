In this project and repository, you will find code and algorithms for the discrete Radon transform (DRT), sometimes also referred to as the finite Radon transform (FRT or FRAT), and its fast version. In what follows, I will try and summarise the algorithms to best understand the mathematics involved.

## Introduction
The Radon transform (RT) is an important mathematical concept used to make devices such as computed tomography (CT) and magnetic resonance imaging (MRI) scanners possible. In fact, the field of tomography is largely made possible by this transform, since it is defined as [the field of recovering a object from its projected views](https://en.wikipedia.org/wiki/Tomography). Simply put, the RT is a set of projected views of a function, where the view is generated from a penetrating ray that sums the density of 'material' encountered. For the case of x-rays, the x-ray 'sum' is the attenuation caused by its interaction with different densities of matter of the specimen.

## Slice Theorem
The reconstruction of the RT, i.e. the process of recovering the 2D function f from its 1D projections, utilises an important property of the 2D Fourier transform (FT). The property is know as the slice theorem (or central projection theorem) and it states that the (FT of the) projection of f (at angle theta) is actually a slice of the 2D FT (at angle theta + 90 degrees). The figure below shows an example function f and a projection on the left with its corresponding FT and the slice on the right. 

[[https://github.com/shakes76/ChaoS/blob/master/figs/fst.png]]

This means that placing a number of slices at different angles slowly fills 2D FT space. If an very large number (theoretically an infinite number) is placed into 2D FT, the space should filled up and the function f recovered directly via the 2D inverse FT.

## Discrete Slice Theorem
In much the same way the FT has a slice theorem as above, the discrete Fourier transform (DFT) has an equivalent theorem called the discrete Fourier slice theorem (FST). However, just as discretising and band-limiting the FT results in a periodic discrete Fourier space, the same occurs for the slice theorem. The discrete FST states that the (DFT of the) discrete periodic projection of a band-limited function f is actually a discrete periodic slice of the 2D DFT. This may seem complicated, but it merely means that we have periodic boundary conditions in our space/image. The DRT is simply the set of discrete periodic projections analogous to the convention RT. Most importantly though, the discrete nature means that we no longer require infinite number of projections anymore, we only need a finite number, which ends up drastically simplifying things! The example of how the fast version of the DRT can be computed is given below.

[[https://github.com/shakes76/ChaoS/blob/master/figs/flowchart_dfst.png]]