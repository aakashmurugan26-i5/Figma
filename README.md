# Ex09 Event Registration Web Application
## Date: 11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="logo" src="img/logo-1.png" />
<div class="text-wrapper" >LOGIN</div>
<div class="rectangle" ></div>
<div class="rectangle" ></div>
<div class="div" >User id :</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Password :</div>
<div class="text-wrapper-3" >Create a Account</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-4" >Login</div></div>
</body>
</html>
   
globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Black", "weight": "900", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Black";
  src: local("Inter-Black");
}

style.css

.iphone {
  overflow: hidden;
  background-image: url(./img/0f3d6faddbef2075522add627fa31cf9-1.png);
  background-size: 100% 100%;
  width: 100%;
  min-width: 397px;
  min-height: 844px;
  position: relative;
}

.iphone .logo {
  position: absolute;
  top: 21px;
  left: 0;
  width: 391px;
  height: 79px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.iphone .text-wrapper {
  position: absolute;
  top: 231px;
  left: 128px;
  width: 201px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle {
  position: absolute;
  top: 360px;
  left: 17px;
  width: 363px;
  height: 62px;
  background-color: #d9d9d9;
}

.iphone .div {
  position: absolute;
  top: 321px;
  left: 17px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle-2 {
  position: absolute;
  top: 493px;
  left: 17px;
  width: 364px;
  height: 63px;
  background-color: #d9d9d9;
}

.iphone .text-wrapper-2 {
  position: absolute;
  top: 454px;
  left: 17px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .text-wrapper-3 {
  position: absolute;
  top: 721px;
  left: 57px;
  width: 376px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone .rectangle-3 {
  position: absolute;
  top: 594px;
  left: 105px;
  width: 195px;
  height: 51px;
  background-color: #2286ea;
}

.iphone .text-wrapper-4 {
  position: absolute;
  top: 600px;
  left: 159px;
  font-family: "Inter-Black", Helvetica;
  font-weight: 900;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

```

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/b6009961-992c-43da-860a-5ecad8c0692b" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
