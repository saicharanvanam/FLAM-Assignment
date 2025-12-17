# Interactive Bézier Rope Simulation

## Overview
This project demonstrates an interactive cubic Bézier curve that behaves like a flexible rope.
The curve responds smoothly to user input using a spring-damping physics model.

## Mathematics
The cubic Bézier curve is computed manually using four control points.
Points along the curve are sampled using the standard Bézier equation.
Tangent vectors are calculated using the analytical derivative of the curve.

## Physics Model
The middle control points follow a spring equation with damping.
This creates natural, elastic motion similar to a rope reacting to force.

## Interaction
Mouse movement controls the target position of the curve.
The animation runs in real time using requestAnimationFrame.

## Technology
HTML Canvas and vanilla JavaScript are used.
No built-in Bézier or physics libraries are used.
