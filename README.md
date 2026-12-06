# Ex07 Smiley Drawing using HTML5 Canvas
## Date:6/12/2026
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
    <title>Smiley Face</title>
    <style>
        canvas{
        
            border: 8px solid darkorchid;
            border-radius: 20px;
        }
    </style>
</head>
<body>  
    <canvas id="smile" height="600" width="700"></canvas>
    <script>
        var v= document.getElementById('smile');
        var ctr=v.getContext('2d');
        ctr.beginPath();
        ctr.arc(290,290,150,0,2*Math.PI);
        ctr.fillStyle="yellow";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(220,230,12,0,2*Math.PI);
        ctr.fillStyle="black";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(290,350,50,0,Math.PI);
        ctr.fillStyle="red";
        ctr.fill();
        ctr.beginPath();
        ctr.arc(350,230,12,0,2*Math.PI);
        ctr.fillStyle="black";
        ctr.fill();
        ctr.font = "italic 30px Arial";
        ctr.fillStyle = "black";
        ctr.fillText("Lakshika S-(26019050)", 200, 500);
    </script>
</body>
</html>
```


## OUTPUT
![alt text](<Screenshot (141).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
