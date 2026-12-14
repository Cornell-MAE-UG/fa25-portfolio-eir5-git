---
layout: project
title: MAE 4272 Final Blade Design
---


## Project Overview
In my Fluids and Heat Transfer Lab class, my four person team designed, 3D printed, and tested a three bladed wind turbine rotor in a wind tunnel. The objective of this project was to maximize the szhaft power at a target freestream wind speed. We used a speed of 4.78 m/s which was the mode ofa prescribed Weibull wind distribution. My group and I kept the rotor speed below 2,000 RPM and the shaft torque within the 3.5 Ncm limit. The torque limit was due to the specific magnetic particle brake. We also had various constraints to work around such as the design being limited at a 6 inch blade span, 1 inch radius hub, and having an axial depth within 2 inches.

## Design Process & Modeling
For our analysis and modeling we used a NACA 4412 airfoil profile since it had a desireable lift to drag ratio and thickness in its structure. My group and I wrtoe a custom MATLAB BEM solver to do a computer analysis of 50 potential roational speeds across 21 radial sections. We also applied a Betz/Schmitz optimation to make sure that we kept an option angle of attack of 7 degrees at 951 RPM, tip speed ratio of 3.7, chord tapering at 67.1mm at the root, chord tapering of 19.6mm at the tip, and a twist distribution from 44.6 to 3.2 degrees. We exported the geometry into Autodesk's Fusion 360 to loft the CAD model with a root attachment block, dimensional constraints, and printed the blade with SLA in an Accura 25 resin for the fine. We used these material to 3D print our blade to that was fine surface resolution and smooth geomtry to reduce drag losses and structural integrity.With our analysis we found a nominal factor of safety of 8.9 under worst case runaway loads.

## Testing Summary and Data Analysis
After printing our blade, we evaluated it in Cornell's Upson Hall wind tunnel. The wind tunnel was hooked up with a Pitot-static tube, tachometer, and B5Z magnetic particle brake. The magnetic particle brake swept the excitization current from free spin to stall at 4 and 5 m/s. We acheived a peak power of 0.36W at 4 m/s and 1.12W at 5 m/s.The real world power fell below our idealized 3.57W model and peaked at a higher tip speed ratio because our simulation neglected tip losses. We also used a high Reynolds number rather than the tunnels actual low Reynolds number regime. When performing an overspeed run at 6 m/s, the blade fractured at the root at around 3,000 RPM. This demonstated how abrupt geometric transitions at the root's attachment block, cyclic dynamic loading, and brittle SLA material can create local stress concentrations that smooth beam safety factors fails to capture.

## My Contributions to the Project
Since my strenths within group projects is design and organization, I kept tabs and notes on more clerical projects within the group. I designed lab reports, assigned roled to my group mates, and organized timing to work together on projects. I also felt it was beneficial for me to continously ask questions on what my group mates were working on so that there was a check and balances system within specific roels that each group member worked on.

## Figures
<h2>Figures</h2>
<div style="display: flex; gap: 16px; justify-content: space-between; align-items: flex-start; flex-wrap: wrap;">
  <figure style="flex: 1; min-width: 240px; margin: 0;">
    <img src="{{ '/assets/images/bladecad.jpeg' | relative_url }}" alt="CAD model of NACA 4412 blade" style="width: 100%; height: auto; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; color: #555; margin-top: 6px;">Figure 1: Lofted NACA 4412 CAD model with root attachment block.</figcaption>
  </figure>
  <figure style="flex: 1; min-width: 240px; margin: 0;">
    <img src="{{ '/assets/images/runawaywind.png' | relative_url }}" alt="Measured power curves" style="width: 100%; height: auto; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; color: #555; margin-top: 6px;">Figure 2: Measured shaft power curves at 4 m/s and 5 m/s.</figcaption>
  </figure>
</div><h2>Figures</h2>
<div style="display: flex; gap: 16px; justify-content: space-between; align-items: flex-start; flex-wrap: wrap;">
  <figure style="flex: 1; min-width: 240px; margin: 0;">
    <img src="{{ '/assets/images/bladecad.jpeg' | relative_url }}" alt="CAD model of NACA 4412 blade" style="width: 100%; height: auto; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; color: #555; margin-top: 6px;">Figure 1: Lofted NACA 4412 CAD model with root attachment block.</figcaption>
  </figure>
  <figure style="flex: 1; min-width: 240px; margin: 0;">
    <img src="{{ '/assets/images/runawaywind.png' | relative_url }}" alt="Measured power curves" style="width: 100%; height: auto; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; color: #555; margin-top: 6px;">Figure 2: Measured shaft power curves at 4 m/s and 5 m/s.</figcaption>
  </figure>
</div>