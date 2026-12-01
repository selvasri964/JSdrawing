# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
PROGRAM

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JS Drawing</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h2>JavaScript Drawing Application</h2>
  <div class="controls">
    <label for="shape">Shape:</label>
    <select id="shape">
  <option value="freehand">Freehand</option>
  <option value="line">Line</option>
  <option value="rectangle">Rectangle</option>
  <option value="circle">Circle</option>
</select>
    <button id="clearBtn">Clear</button>
  </div>


OUTPUT

<img width="1571" height="832" alt="Screenshot 2026-11-30 204646" src="https://github.com/user-attachments/assets/4e39e663-37a1-4c32-b6fe-a3cfe44f66cc" />


RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
