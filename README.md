# Ex08 Event Registration Web Application
## Date:08.12.2026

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
PAGE 1:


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
<div class="android-compact" ><img class="bee" src="img/bee1-1.png" />
<div class="text-wrapper" >COMPETITION</div>
<img class="logo" src="img/logo-1.png" />
<div class="div" >SPELL BEE</div>
<div class="rectangle" ></div>
<div class="text-wrapper-2" >LOGIN</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-3" >REGISTER</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-Bold";
  src: local("Fredoka-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-SemiBold";
  src: local("Fredoka-SemiBold");
}


style.css


.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 613px;
  min-height: 817px;
  position: relative;
}

.android-compact .bee {
  position: absolute;
  top: 0;
  left: 0;
  width: 613px;
  height: 816px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 334px;
  left: 98px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .logo {
  position: absolute;
  top: 36px;
  left: 27px;
  width: 560px;
  height: 84px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-compact .div {
  position: absolute;
  top: 241px;
  left: 70px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle {
  top: 469px;
  position: absolute;
  left: 167px;
  width: 279px;
  height: 62px;
  background-color: #e0e423;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 480px;
  left: 253px;
  font-family: "Fredoka-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  top: 565px;
  position: absolute;
  left: 167px;
  width: 279px;
  height: 62px;
  background-color: #e0e423;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 576px;
  left: 227px;
  font-family: "Fredoka-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}



PAGE 2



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
<div class="android-compact" ><img class="bee" src="img/bee1-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >Join the Hive!</div>
<div class="div" >Registration Form</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Full Name</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-3" >Gender</div>
<div class="text-wrapper-4" >Age</div>
<div class="text-wrapper-5" >Register Number</div>
<div class="text-wrapper-6" >Department</div>
<div class="text-wrapper-7" >Mobile Number</div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-8" >Email ID</div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-9" >REGISTER</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Baloo 2-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Baloo 2-ExtraBold";
  src: local("Baloo 2-ExtraBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-Bold";
  src: local("Fredoka-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Poppins-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Poppins-Regular";
  src: local("Poppins-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-SemiBold";
  src: local("Fredoka-SemiBold");
}

style.css


.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 613px;
  min-height: 817px;
  position: relative;
}

.android-compact .bee {
  position: absolute;
  top: 0;
  left: 0;
  width: 613px;
  height: 816px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 279px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 140px;
  left: 60px;
  font-family: "Baloo 2-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 37px;
  left: 75px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  position: absolute;
  top: 215px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 217px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-3 {
  position: absolute;
  top: 341px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .rectangle-4 {
  position: absolute;
  top: 403px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .rectangle-5 {
  position: absolute;
  top: 467px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .rectangle-6 {
  position: absolute;
  top: 529px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 281px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 341px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 407px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 468px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 529px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-7 {
  position: absolute;
  top: 591px;
  left: 48px;
  width: 443px;
  height: 38px;
  background-color: #ffffff;
}

.android-compact .text-wrapper-8 {
  position: absolute;
  top: 592px;
  left: 60px;
  font-family: "Poppins-Regular", Helvetica;
  font-weight: 400;
  color: #b0b0b0;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-8 {
  position: absolute;
  top: 674px;
  left: 133px;
  width: 279px;
  height: 62px;
  background-color: #e0e423;
}

.android-compact .text-wrapper-9 {
  position: absolute;
  top: 683px;
  left: 188px;
  font-family: "Fredoka-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}




PAGE 3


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
<div class="android-compact" ><img class="bee" src="img/bee1-1.png" />
<div class="contact-us" >Contact us:<br/>saveethaengineeringcollege@gmail.com<br/>Phone:<br/>+91 1236547890</div>
<p class="we-are-all-eagerly" >We are all eagerly waiting for your<br/>participation in the competition!!</p>
<div class="u-rishinder" >U Rishinder<br/>(26008317)</div>
<div class="text-wrapper" >Thank you</div>
<p class="ROUND-WORD" > ROUND 1: WORD DICTATION<br/><br/> ROUND 2: VISUAL SPELLING<br/><br/> ROUND 3: MISSING LETTERS<br/><br/> ROUND 4: HOMOPHONES CHALLENGE<br/><br/> ROUND 5: RAPID FIRE SPELL<br/><br/> ROUND 6: WORD MEANING &amp; ORIGIN<br/><br/> FINAL ROUND: CHAMPIONSHIP BEE</p>
<div class="div" >Spell Bee Rounds</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-Medium";
  src: local("Fredoka-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fredoka-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fredoka-Bold";
  src: local("Fredoka-Bold");
}


style.css



.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 613px;
  min-height: 817px;
  position: relative;
}

.android-compact .bee {
  position: absolute;
  top: 0;
  left: 0;
  width: 613px;
  height: 816px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.android-compact .contact-us {
  position: absolute;
  top: 693px;
  left: 20px;
  font-family: "Fredoka-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .we-are-all-eagerly {
  position: absolute;
  top: 604px;
  left: 140px;
  font-family: "Fredoka-Medium", Helvetica;
  font-weight: 500;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .u-rishinder {
  position: absolute;
  top: 745px;
  left: 469px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 546px;
  left: 140px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .ROUND-WORD {
  position: absolute;
  top: 153px;
  left: 71px;
  width: 521px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 43px;
  left: 71px;
  font-family: "Fredoka-Bold", Helvetica;
  font-weight: 700;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}


```
## OUTPUT:
<img width="543" height="721" alt="image" src="https://github.com/user-attachments/assets/4c4692c7-7df3-4523-a09a-8539086d1257" />

<img width="608" height="802" alt="image" src="https://github.com/user-attachments/assets/f6b36825-7e4f-43d0-aa7d-a5c71e099847" />

<img width="591" height="776" alt="image" src="https://github.com/user-attachments/assets/4e6a0756-354f-4d43-9dfd-81e50a011ab8" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
