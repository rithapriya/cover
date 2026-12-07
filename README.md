# Ex.06 Book Front Cover Page Design
## Date:07/12/2026
# Reference No: 26012923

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
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>The Hidden V</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
      background: #242424;
      font-family: Arial, Helvetica, sans-serif;
    }

    .book-cover {
      position: relative;
      isolation: isolate;
      overflow: hidden;
      width: min(100%, 420px);
      aspect-ratio: 2 / 3;
      padding: 5%;
      color: #fff;
      background:
        linear-gradient(
          165deg,
          transparent 0 52%,
          #46cbed 52.2% 69%,
          #47c2e1 69.2% 83%,
          #46bbe9 83.2%
        ),
        linear-gradient(145deg, #46b5e1, #47b0da 65%, #47bbe2);
      box-shadow: 0 18px 50px #0009;
    }

    .book-cover::before {
      content: "";
      position: absolute;
      z-index: -1;
      inset: 1%;
      border: 1px solid #211f1f55;
      pointer-events: none;
    }

    .publisher {
      display: inline-block;
      padding-bottom: 8px;
      border-bottom: 2px solid #f2ecec;
      color: #351b19;
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 0.04em;
    }

    h1 {
      margin: 13% 0 0;
      color: #fff4e9;
      font-family: "Courier New", Courier, monospace;
      font-size: clamp(25px, 7vw, 37px);
      line-height: 1.15;
      text-align: center;
      text-shadow: 0 2px 2px #a82d23;
    }

    .subtitle {
      margin: 10% 0 0;
      color: #fff3e9;
      font-size: clamp(13px, 3.5vw, 17px);
    }

    .photo {
      position: absolute;
      right: 7%;
      bottom: 17%;
      width: 29%;
      height: 23%;
      object-fit: cover;
      object-position: center 25%;
      border: 3px solid #f5eee7;
      background: #fff;
      box-shadow: 0 3px 10px #80251d66;
    }

    .edition {
      position: absolute;
      right: 5%;
      bottom: 15%;
      left: 5%;
      padding-bottom: 7px;
      border-bottom: 2px solid #fff;
      color: #351b19;
      font-size: clamp(14px, 3.8vw, 17px);
      font-weight: 800;
    }

    .author {
      position: absolute;
      right: 5%;
      bottom: 8%;
      left: 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: #fff4e9;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(14px, 3.8vw, 17px);
      font-weight: bold;
    }

    .author .publisher-mark {
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
    }

    @media print {
      body {
        min-height: auto;
        padding: 0;
        background: #fff;
      }

      .book-cover {
        width: 100%;
        box-shadow: none;
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
      }
    }
  </style>
</head>

<body>
  <main class="book-cover" aria-label="Book cover">
    <div class="publisher">Anil's Time </div>

    <h1>
      The<br>
      Hidden<br>
        v
    </h1>

    <p class="subtitle">The Untold Legacy</p>

    <img
      class="photo"
      src="ritha.jpeg"
      alt="Portrait of Ritha Priya"
    >

    <div class="edition">Extended Edition</div>

    <div class="author">
      <span>Ritha Priya</span>
      <span class="publisher-mark"></span>
    </div>
  </main>
</body>
</html>
```



## OUTPUT:
![alt text](<bookcover/bookapp/static/Screenshot 2026-12-07 214802.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
