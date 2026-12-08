# Ex.06 Book Front Cover Page Design
## Date:08.12.2026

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
    <title>Book Front Cover</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Georgia, serif;
            background-color: #e8e8e8;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* Book Cover */
        .book {
            width: 350px;
            height: 525px;

            background-image: url("back.png");
            background-size: 100% 100%;
            background-repeat: no-repeat;
            background-position: center;

            position: relative;
            text-align: center;
            color: white;

            box-shadow: 10px 10px 20px gray;
        }

        /* Title Section */
        .cover-content {
            position: absolute;
            top: 12%;
            left: 0;
            width: 100%;
            padding: 0 20px;
            text-align: center;
        }

        /* Small Heading */
        .book h3 {
            font-size: 15px;
            color: #d4af37;
            letter-spacing: 3px;
            margin-bottom: 35px;
        }

        /* Main Title */
        .book h1 {
            font-size: 32px;
            line-height: 1.3;
            text-align: center;
            text-transform: uppercase;
            margin-bottom: 15px;
        }

        /* Subtitle */
        .book h2 {
            font-size: 16px;
            font-weight: normal;
            text-align: center;
            color: #d4af37;
        }

        /* Author Name */
        .author {
            position: absolute;
            bottom: 8%;
            left: 0;
            width: 100%;
            text-align: center;
            font-size: 17px;
            letter-spacing: 2px;
            color: #d4af37;
        }

    </style>
</head>

<body>

    <div class="book">

        <div class="cover-content">

            <h3>THE ART OF LEARNING</h3>

            <h1>
                THE POWER<br>
                OF KNOWLEDGE
            </h1>

            <h2>
                Unlock Your Mind, Shape Your Future
            </h2>

        </div>

        <div class="author">
            By Mohamed Sameer
        </div>

    </div>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-08 084136.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
