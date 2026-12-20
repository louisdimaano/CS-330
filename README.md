# CS-330 Computational Graphics and Visualization

A 3D desk scene built in C++ and OpenGL for the SNHU CS-330 final project.

![3D desk scene](scene.png)

## About the project

The scene recreates a photo of a work desk: a monitor on an L-shaped stand, a keyboard and mouse, a charcoal coffee mug, a stack of notebooks, and a pencil cup with three pencils. Every object is built from basic shapes (boxes, planes, cylinders, cones, a half torus, and a half sphere), with textures, Phong lighting from four point lights, and a camera you can fly around the scene.

**Controls:** WASD to move, Q and E to go up and down, mouse to look around, scroll wheel to change speed, O for orthographic view, P for perspective view.

**Files in this repository:**

- The 3D scene ZIP folder: the Visual Studio project, source code, shaders, textures, and the compiled EXE
- `Module Seven Design Decisions .docx`: my write-up of the design and development choices

## Reflection

### How do I approach designing software?

I start by breaking the problem into pieces I already know how to build. For this project, that meant looking at the desk photo and turning each object into basic shapes before writing any code. The monitor became a few boxes with a plane for the screen, the mug became a cylinder with a half torus for the handle, each pencil became a cylinder with a cone tip, and the mouse became a squashed half sphere. I put that breakdown in my Milestone One proposal along with a build order, starting with the desk and the boxes and saving the mug and pencils for later since they were harder.

The design skill I grew the most was planning the look of a scene. I had to decide where every object sits, what material each surface should have (a shiny glaze on the mug, matte paper on the notebooks), and where the lights go. I ended up with a warm main light, a cool fill light, and a faint blue light near the monitor to fake the glow from the screen. I also learned that a plan has to bend. My proposal called for a tapered cylinder for the mug, but the course's version narrowed too much at the top, so I switched to a regular cylinder.

That same process carries over to other work. Breaking a big goal into small parts, deciding what order to build them in, and adjusting the plan when something doesn't fit is how I'd approach a backend service or any larger program.

### How do I approach developing programs?

I build in small steps and run the program after each one. The milestones pushed me into this: first one object, then camera controls, then textures, then lighting, and finally the full scene. Each step added one layer on top of code that already worked, so when something broke it was much easier to tell what caused it.

Iteration showed up most in the lighting. My first lit version looked flat because the course's materials default to zero, so nothing reflected light until I set a material on every object. Later, rotated shapes were shaded wrong because the vertex shader wasn't transforming the normals, and I fixed that with a normal matrix. Even with three lights, the right sides of the pencil cup and mouse still looked gray, so I added a fourth light on that side. Each fix came from running the scene, looking at it from a few angles, and adjusting.

My code organization changed across the milestones too. In Milestone Two I had just two functions, one for the desk and one for the mug. By the final project, every object had its own function, and I wrote helpers that take parameters, like `RenderPencil(base, length, xRot, zRot)`, so all three pencils come from one function at different angles. Separate functions for loading textures, defining materials, and setting up lights made the scene easier to change without breaking something else.

### How can computer science help me in reaching my goals?

For school, this course gave me a working feel for the math behind graphics. Moving, rotating, and scaling objects and the camera is all matrix math, and seeing it on screen made vectors and transformations click in a way they didn't on paper. It also made me a better debugger. A mistake in graphics code usually shows up as something you can see, and you have to trace it back to the line that caused it. That habit will help in later courses as the programs get bigger.

Professionally, I'm aiming for backend development with Python, so I probably won't be writing shaders for a living. Visualization still matters there. Dashboards, charts, and system diagrams all depend on presenting information clearly, and this course got me thinking about how people actually read what's on a screen. I also run a small 3D printing business, and every model I print is a mesh of triangles like the shapes in this course. One project I'd like to build is a 3D preview on my order form, using a web library like three.js, so customers can spin a model around before they order.
