---
layout: project
title: Mechanics of Engineering Materials
description: Torque Wrench Project
technologies: Fusion360, Ansys
image: /assets/images/torquewrench.png
---

We are required to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf. A bare bones geometry is provided and hand-calculated in the following image. 
<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/handcalcs.jpg' | relative_url }}"
       alt="Baseline torque wrench hand calculations"
       style="width: 80%; height: auto; display: block; margin: auto;">
  <figcaption>
    <em>Figure 1. Hand calculations for the baseline torque wrench design.</em>
  </figcaption>
</figure>


<p>
Afterwards, the following code is used to calculate maximum
normal stress and displacement as well as whether or not
it passes the tests.
</p>

<pre><code>
# -*- coding: utf-8 -*-
"""
Created on Tue Dec  8 22:28:25 2026

@author: Yanna
"""
import math

#Geometry and loading
T = 600
L = 25
h = 0.45
b = 0.5

#Material properties (AISI 4140 Alloy Steel, 650 degrees)
E = 30.75e6       #psi
sigma_y = 95.15e3   #psi (yield strength)
KIC = 59.15e3        #psi*sqrt(in)
sigma_a = 70e3   #fatigue strength, psi
rho = 0.29        #poisson ratio
cost = 0.619      #USD/lb

#Environmental Considerations
recycle = 'Recyclable: Yes'
resistance_freshwater = 'Freshwater Resistance: Acceptable'
weldability = 'Weldability: Good'

#Fracture properties
a = 0.04          #in
F = 1.12          #geometry correction factor

#Equations:
    
#Applied force and bending moment
P = T / L
M = P * L

#Moment of inertia
I = b * h**3 / 12
y = -h / 2

#Maximum normal stress
sigma_max = -M * y / I

#Deflection (derived from Castigliano)
delta = P * L**3 / (3 * E * I)

#Strength safety factor (ductile material)
sigma_1 = sigma_max
sigma_2 = 0

sigma_VM = math.sqrt(sigma_1**2
                     - sigma_1*sigma_2
                     + sigma_2**2)

Xo = sigma_y / sigma_VM

#Fracture safety factor
S = sigma_max
KI = S * F * math.sqrt(math.pi * a)
XK = KIC / KI

#Fatigue safety factor
sigma_min = -sigma_max
sigma_m = (sigma_max + sigma_min) / 2
sigma_a_hat = sigma_max - sigma_m
R = sigma_min / sigma_max

XS = sigma_a / sigma_a_hat

#Weight and cost
W = rho * b * h * L
C = W * cost

#Results
print("Maximum stress (ksi):", sigma_max / 1000)
print("Deflection (in):", delta)
print("Strength safety factor:", Xo)
print("Crack Growth safety factor:", XK)
print("Fatigue safety factor:", XS)
print("Weight (lb):", W)
print("Cost ($):", C)

#Check requirements
print(recycle)
print(resistance_freshwater)
print(weldability)

if delta >= 1 and Xo >= 2 and XK >= 2 and XS >= 1.5:
    print("PASS")
if delta < 1:
    print("Displacement FAIL")
if Xo < 2:
    print("Strength FOS FAIL")
if XK < 2:
    print("Crack Growth FOS FAIL")
if XS < 1.5:
    print("Fatigue FOS FAIL")
    
</code></pre>

<p>
The results from the code are shown below.
</p>
Maximum stress (ksi): 35.55555555555556
Deflection (in): 1.0706279902305194
Strength safety factor: 2.67609375
Crack Growth safety factor: 4.1900993973444205
Fatigue safety factor: 1.96875
Weight (lb): 1.63125
Cost ($): 1.00974375
Recyclable: Yes
Freshwater Resistance: Acceptable
Weldability: Good
PASS

Questions:
1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM and hand calculated maximum normal stresses are different because the hand calculations were made with a simplified model that views the system as a cantilever beam that is being deformed by a point load. However, the actual model includes the drive that is clamped only up to a certain point, meaning there are stress concentrations that are not taken into account in my hand calculations. After probing the edge parts of where our “clamped” cantilever end would be on our simplified model on the FEM model, I found a normal stress of 35,832 psi while the hand calculation produced a max normal stress of 35,560 psi. 

2. How do the FEM and hand calculated displacements compare? If they differ, why?

The hand calculated displacement was 0.421 inches while the FEM produced 0.46577 inches. The hand calculated displacement is less due to the fact that the torsional displacement and possible shear displacement are not included. The FEM model is 3D and much more accurate and complicated than a simplified 2D cantilever displacement from a singular point load. 

<div style="display: flex; flex-wrap: wrap; gap: 20px; justify-content: center;">

  <figure style="flex: 1 1 280px; max-width: 450px; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/baselinestress.png' | relative_url }}"
         alt="Baseline FEM normal stress"
         style="width: 100%; height: auto;">
    <figcaption>Figure 2. Baseline normal stress distribution.</figcaption>
  </figure>

  <figure style="flex: 1 1 280px; max-width: 450px; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/baselinedisplacement.png' | relative_url }}"
         alt="Baseline FEM displacement"
         style="width: 100%; height: auto;">
    <figcaption>Figure 3. Baseline displacement distribution.</figcaption>
  </figure>

</div>


<h2>My Design</h2>

I changed the length from 16 inches to 25 inches and decided on a different material.

<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/mydesignmaxstress.png' | relative_url }}"
       alt="Optimized design maximum normal stress"
       style="width: 70%; height: auto; display: block; margin: auto;">
  <figcaption>
    <em>Figure 4. FEM normal stress distribution of the proposed design</em>
  </figcaption>
</figure>

<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/mydesigndisplacement.png' | relative_url }}"
       alt="Optimized design displacement"
       style="width: 70%; height: auto; display: block; margin: auto;">
  <figcaption>
    <em>Figure 5. FEM displacement distribution of the proposed design</em>
  </figcaption>
</figure>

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