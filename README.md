# Ex09 Event Registration Web Application
## Date:19-12-2026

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
Homepage:
index.html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" ><img class="img" src="img/image-1.png" /></div>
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

style.css
.image {
  width: 549px;
  height: 975px;
}

.image .img {
  position: fixed;
  top: 0;
  left: 71px;
  width: 440px;
  height: 956px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

Eventpage:
index.html
  <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="image" src="img/image-2.png" />
<div class="sports-day-event" >sports&nbsp;&nbsp; day&nbsp;&nbsp;event</div>
<div class="athletics-badminton" >athletics<br/><br/>Badminton<br/><br/>Football<br/><br/>Kho Kho<br/><br/>Hockey<br/><br/>Volley Ball</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

style.css
.iphone-pro-max {
  background-color: #ffffff;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 440px;
  height: 956px;
  aspect-ratio: 0.69;
  object-fit: cover;
}

.iphone-pro-max .sports-day-event {
  position: absolute;
  top: 140px;
  left: 64px;
  width: 334px;
  -webkit-text-stroke: 1px #ff1515;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: var(--iris-100);
  font-size: 40px;
  letter-spacing: -1.2px;
  line-height: 48px;
}

.iphone-pro-max .athletics-badminton {
  position: absolute;
  top: 243px;
  left: 69px;
  width: 330px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #c32121;
  font-size: 40px;
  letter-spacing: -1.2px;
  line-height: 48px;
}

styleguide.css
:root {
  --iris-100: rgba(93, 95, 239, 1);
}

Registration:
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="image" src="img/image-3.png" />
<div class="text-wrapper" >Event Registration Form</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Gender</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Age</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >Department</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-5" >Events to be register</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-6" >Mobile number</div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-7" >Email id</div>
<div class="text-wrapper-8" >Full name</div>
<div class="text-wrapper-9" >Reference Number</div></div>
</body>
</html>

globles.css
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

style.css
.image {
  width: 638px;
  height: 956px;
}

.image .img {
  position: fixed;
  top: 0;
  left: 61px;
  width: 440px;
  height: 956px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

```

## OUTPUT:
<img width="1307" height="903" alt="image" src="https://github.com/user-attachments/assets/47eb1654-a599-4921-802b-811c434758df" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
