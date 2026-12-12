# MassCompose Devlog

These are the development journal entries for MassCompose, from the first mass-properties script written for UAV NeoSIM to the PyPI release and the final ship. They were first posted on the project's Hack Club Pixl page and are collected here, oldest first, so the whole build history lives next to the code.

| # | Entry | Time logged |
|---|---|---|
| 1 | [Initial mass composer script for UAV NeoSIM](#1-initial-mass-composer-script-for-uav-neosim) | ~4-4.5 h |
| 2 | [All PyTests pass for the module](#2-all-pytests-pass-for-the-module) | ~5.5 h |
| 3 | [Demo Python application](#3-demo-python-application) | 5.2 h |
| 4 | [Uploaded to PyPI](#4-uploaded-to-pypi) | ~20 min |
| 5 | [README updates](#5-readme-updates) | 20 min |
| 6 | [Final ship message](#6-final-ship-message) | |

---

## 1. Initial mass composer script for UAV NeoSIM

*11/11/2026*

The initial mass composer script for UAV NeoSIM is done and bug free! This project started off as a small personal project targeted at adding a feature to UAV NeoSIM (A drone simulation created on Unity) where users can import their own custom drone models and fly them around.

A python mass-properties script was created that takes in the imported stl, mass density, and specific point masses for objects such as the motors, the battery, and the computers to calculate the inertial tensors. Out of this working mass composing script evolved the larger idea to make a python package with a more general version of a masscompose function.

The idea is to help out game and sim devs everywhere by giving them an easy way to create their own rigidbody physics objects that need the additonal of additional masses. mass-properties (The initial module) took advantage of the trimesh module to calculate the COM and the original inertial tensor from here. The parallel axis theorem was added to calculate the changed COM and inertial tensors with the addition of the point masses.

This “backend” of sorts had three parts, the most important being udp_listener which communicated back and forth with unity to recieve coordinates and masses and sent coordinates and masses. This backend serves as the logical backbone that this python package can be finished.

Hours: ~4-4.5

![screenshot](https://cdn.hackclub.com/01a1c8de-02e7-7478-8d76-4114b5da0629/journal-1794371354325.png)

---

## 2. All PyTests pass for the module

*11/11/2026*

All PyTests pass for the module!!

I have taken what I built for UAV NeoSIM and have expanded it to become a python package. As I have been building this module. I have incorporated Pytests through each of the steps to ensure the linear algebra is being done correctly.

![screenshot](https://cdn.hackclub.com/01a1c8ea-f862-7e47-ae4d-069d76e78174/journal-1794372204033.png)

Currently the module is broken up into the four stps listed above: types.py, mesh.py, compose.py, and validate.py

**types.py:** Defines the basic containers the other files pass around: a point mass (a weight at a spot), a mesh body (the 3D shape's mass info) and the final combined mass properties, and defines the units a 3D model can be in (mm, cm or m) and the scale factor that converts each one to metres.

**mesh.py** It reads a 3D model file (usually an STL) and works out the object's mass, its balance point (centre of mass) and how hard it is to spin (inertia) usign trimesh

**compose.py** takes the 3D model and any extra weights, such as a battery or motor, and gives the properties of the whole assembly.
It finds the new overall balance point by averaging the positions of all the parts

**validate.py** It checks that an inertia result could come from a real object. The checks are that the numbers are symmetric, that none are negative, and the object's principal axes.

This module was tested using pytest and an example model and point masses.

![screenshot](https://cdn.hackclub.com/01a1c8fe-96a5-7108-b8e3-4666e7c8ae7c/journal-1794373489928.png)

Hours: ~ 5.5

---

## 3. Demo Python application

*11/11/2026*

Demo Python Application:

![screenshot](https://cdn.hackclub.com/01a1c8f0-e07a-701a-a0db-aefde6a5011d/journal-1794372591131.png)

To better showcase the abilities of Mass Compose and visualize it. I have also created a demo application. The demo is fully python and can be downloaded from GitHub. It uses PyVista for rendering the 3D meshes, NumPy for some basic error work, and then Pillow so images can be shown in Tkinter. Obviously, Tkinter is used for the UI ,and masscompose is the one doing all the math behind this app. Most importantly, the Mesh shows you the Center of Mass as well as the point mass. You can see how the point masses affect the COM.

Hours: 5.2

---

## 4. Uploaded to PyPI

*11/11/2026*

The Python Package has been uploaded to PYPI by packaging it with twill. Additioanally, the demo is also up and running in the repo in the releases section where someone can download the zip file and run the run.py script to install the required dependencies and launch the demo program

![screenshot](https://cdn.hackclub.com/01a1c8f4-70d9-71f6-ac6b-9fc282c9ef2d/journal-1794372824237.png)

Time: ~ 20 mins

---

## 5. README updates

*11/11/2026*

A new version was uploaded to PyPI called v.0.1.1 that contains an updated README with instructions on how to access the demo as well as a general decluttering of the file

![screenshot](https://cdn.hackclub.com/01a1c8f6-d9b6-7976-ad1b-a4a079e9ec41/journal-1794372982629.png)

Time: 20 mins

---

## 6. Final ship message

*11/11/2026*

I am shipping Masscompose, a downloadable Python package that extends trimesh’s capabilities by allowing users to add point masses to existing STL meshes to calculate the center of mass and inertia tensors.

This project initially came from the development of a UAV Unity simulation where I was exploring the importance of custom drone designs, and I used a trimesh-based Python backend to calculate the physical characteristics of the design for accurate flight. That backend has been rewritten to create masscompose!

The hardest technical challenge was definitely testing the project as we were going on. I had to revisit my pytest and learn how to write tests that ensured the math was being done correctly. However, the hardest part about this period was learning about linear algebra, quaternions, and the effective usage of parallel axis theorem. The bulk of the project revolves around math and manipulating weights and coordinates in a 3D space. 3 Blue 1 Brown videos saved me! I learnt a lot about linear algebra that helped me understand the maths I need to incorporate in compose.py

Also, uploading a package to PYPI feels like a developer milestone, and learning how to package it with twill was interesting as well.

![screenshot](https://cdn.hackclub.com/01a1c8f8-9cfc-75a1-8119-7e81d96c95bf/journal-1794373098129.webp)
