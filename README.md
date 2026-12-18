# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
    <head>
        <title>SMILEY</title>
    </head>
    <body>
        <h1 align="center">Ajai A (26018976)</h1>
        <center>
        <canvas id="my canvas" width="450" height="450"></canvas>
        </center>
        <script>
            var c=document.getElementById('my canvas');
            var ctx=c.getContext('2d');
            ctx.beginPath();
            ctx.arc(200,200,180,0,2*Math.PI);
            ctx.fillStyle= 'Green';
            ctx.strokeStyle='black';
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(135,120,15,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(265,120,15,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(200,200,80,0,Math.PI);
            ctx.fillStyle= 'blue';
            ctx.strokeStyle='black';
            ctx.stroke();
            ctx.fill();
        </script>
    </body>
</html>         

```


## OUTPUT
<img width="1916" height="1013" alt="Screenshot 2026-12-18 113024" src="https://github.com/user-attachments/assets/de74f7dd-8d2d-487b-b3c9-9b8e205dc60f" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
