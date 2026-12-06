# Ex.06 Book Front Cover Page Design
## Date:6-10-26
## reg no :26008603
## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Cover Page</title>
    <style>
        .bookpage {
            width: 400px;
            height: 600px;
            color: white;
            margin-left: auto;
            margin-right: auto;
            padding: 20px;
            font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
            background-color: #1a1a2e;
            background-image: url('back.jpg');
            background-size: cover;
            background-position: center;
            box-sizing: border-box;
        }

        .insight {
            color: white;
            font-weight: bold;
        }

        .hrstyle {
            width: 100px;
        }

        .hrstyle hr {
            border: 1px solid yellow;
        }

        .booktitle {
            font-family: 'Courier New', Courier, monospace;
            font-size: larger;
            text-align: center;
            position: relative;
            top: 20px;
        }

        .subtitle {
            font-family: Georgia, 'Times New Roman', Times, serif;
            font-size: medium;
            text-align: center;
            position: relative;
            top: 25px;
        }

        .mypic {
            position: relative;
            top: 85px;
            left: 230px;
            width: 130px;
            height: 145px;
        }

        .mypic img {
            width: 130px;
            height: 145px;
            object-fit: cover;
            border: 2px solid white;
        }

        .id {
            width: 360px;
            position: relative;
            top: 110px;
        }

        .id hr {
            border: 1px solid orange;
        }

        .author {
            display: inline;
            position: relative;
            color: white;
            top: 115px;
            font-family: Georgia, serif;
            font-size: medium;
        }

        .pub {
            font-size: medium;
            position: relative;
            top: 80px;
            left: 320px;
            font-weight: bold;
        }

        .ed {
            color: white;
            font-size: medium;
            font-family: Verdana, sans-serif;
            position: relative;
            top: 35px;
        }
    </style>
</head>
<body>
    <div class="bookpage">
        <div class="insight">
            TECH INSIGHT
        </div>
        <div class="hrstyle">
            <hr>
        </div>
        <div class="booktitle">
            <h1>Artificial Intelligence: Neural Networks</h1>
        </div>
        <div class="subtitle">
            Deep Learning, Python, and Modern Architectures
        </div>
        <div class="mypic">
            <img src="MyPhoto.jpg" alt="Author Photo">
        </div>
        <div class="id">
            <hr>
        </div>
        <div class="author">
            <p><b>Dr. A. Vikramaditya</b></p>
        </div>
        <div class="pub">
            SEC
        </div>
        <div class="ed">
            <b>Extended Edition</b>
        </div>
    </div>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-06 213423.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
