In this project and repository, you will find code and algorithms for the discrete Radon transform (DRT), sometimes also referred to as the finite Radon transform (FRT or FRAT), and its fast version. In what follows, I will try and summarise the algorithms to best understand the mathematics involved.

## Introduction
The Radon transform (RT) is an important mathematical concept used to make devices such as computed tomography (CT) and magnetic resonance imaging (MRI) scanners possible. In fact, the field of tomography is largely made possible by this transform, since it is defined as [the field of recovering a object from its projected views](https://en.wikipedia.org/wiki/Tomography). Simply put, the RT is a set of projected views of a function, where the view is generated from a penetrating ray that sums the density of 'material' encountered. For the case of x-rays, the x-ray 'sum' is the attenuation caused by its interaction with different densities of matter of the specimen.

## Slice Theorem
The reconstruction of the RT, i.e. the process of recovering the 2D function f from its 1D projections, utilises an important property of the 2D Fourier transform (FT). The property is know as the slice theorem (or central projection theorem) and it states that the (FT of the) projection of f (at angle theta) is actually a slice of the 2D FT (at angle theta + 90 degrees). The figure below shows an example function f and a projection on the left with its corresponding FT and the slice on the right. 

[[https://github.com/shakes76/ChaoS/blob/master/figs/fst.png]]

This means that placing a number of slices at different angles slowly fills 2D FT space. If an very large number (theoretically an infinite number) is placed into 2D FT, the space should filled up and the function f recovered directly via the 2D inverse FT.