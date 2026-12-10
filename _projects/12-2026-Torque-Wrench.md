---
layout: project
title: Mechanics of Engineering Materials
description: Torque Wrench Project
technologies: Fusion360, Ansys
image: /assets/images/torquewrench.png
---

We are required to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf. A bare bones geometry is provided and hand-calculated in the following image. 
<img src="{{ '/assets/images/torquewrench.png' | relative_url }}" alt="Baseline torque wrench geometry">


<p>
Afterwards, the following code is used to calculate maximum
normal stress and displacement as well as whether or not
it passes the tests.
</p>

<pre><code>
import math

#Geometry and loading
T = 600
L = 25
h = 0.45
b = 0.5
</code></pre>

<p>
The results from the code are shown below.
</p>

Questions:
1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM and hand calculated maximum normal stresses are different because the hand calculations were made with a simplified model that views the system as a cantilever beam that is being deformed by a point load. However, the actual model includes the drive that is clamped only up to a certain point, meaning there are stress concentrations that are not taken into account in my hand calculations. After probing the edge parts of where our “clamped” cantilever end would be on our simplified model on the FEM model, I found a normal stress of 35,832 psi while the hand calculation produced a max normal stress of 35,560 psi. 

2. How do the FEM and hand calculated displacements compare? If they differ, why?

The hand calculated displacement was 0.421 inches while the FEM produced 0.46577 inches. The hand calculated displacement is less due to the fact that the torsional displacement and possible shear displacement are not included. The FEM model is 3D and much more accurate and complicated than a simplified 2D cantilever displacement from a singular point load. 

<img src="{{ '/assets/images/baselinedisplacement.png' | relative_url }}" alt="Baseline FEM displacement">

<img src="{{ '/assets/images/baselinestress.png' | relative_url }}" alt="Baseline FEM normal stress">


<h2>My Design</h2>

<img src="{{ '/assets/images/mydesigndimensions.png' | relative_url }}" alt="Optimized torque wrench dimensions">

<img src="{{ '/assets/images/mydesignmaxstress.png' | relative_url }}" alt="Optimized design maximum normal stress">

<img src="{{ '/assets/images/mydesigndisplacement.png' | relative_url }}" alt="Optimized design displacement">

Material Used: 
AISI 4140 Alloy Steel at 650 degrees
#Material properties (AISI 4140 Alloy Steel, 650 degrees)
E = 30.75e6 psi
sigma_y = 95.15e3 psi 
KIC = 59.15e3 psi*sqrt(in)
sigma_a = 70e3 psi
rho = 0.29        
cost = 0.619 USD/lb

The load is applied as a load on the face of the edge of the wrench and the boundary condition was applied to the top 0.4 inches of the drive by zero-ing the displacement in the x, y, and z, creating a fixed boundary for those faces. 

The weight is 1.63 pounds and $1 using the information provided in Granta. The recyclability and machinability is acceptable while the it is somewhat susceptible to corrosion. 

Reflection:
1. We should consider the environmental impacts such as manufacturing and transportatino as well as recyclability of the project at the end of its service life. We touched briefly on that, but more needs to be considered rather than acceptable or not acceptable as well as the amount. Labor costs also need to be considered for manufacturing. 
2. We would need to utilize a greater understanding of heat treatments and different material methods that may affect the mechanical properties of the material.
3. I would need to consider engineering handbooks, research, and more material databses to see what values would need to be higher to yield a larger factor of safety for example. ASME and ASTM standards would have more guidance on product design.
4. Lifelong learning is essential for engineers because materials, technologies, and computational tools are constantly evolving. As a civil engineering student interested in structural engineering, I recognize that design does not have a set course and throughout my career, I will continue to learn through professional development courses and experiences on the job to further educate myself on the technologies being developed. 