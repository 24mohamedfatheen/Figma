# Ex08 Event Registration Web Application
## Date: 03 Dec 2026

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
<svg preserveAspectRatio="none" overflow="visible" style="display: block;" width="30" height="30" viewBox="0 0 30 30" fill="none" xmlns="http://www.w3.org/2000/svg">
<g id="Confirmation check">
<path id="Vector" d="M15 29C22.732 29 29 22.732 29 15C29 7.26801 22.732 1 15 1C7.26801 1 1 7.26801 1 15C1 22.732 7.26801 29 15 29Z" fill="#D5F4E5"/>
<path id="Vector_2" d="M9 15L13 19L21 11" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" stroke="#1A684E"/>
</g>
</svg>
<svg preserveAspectRatio="none" overflow="visible" style="display: block;" width="92" height="92" viewBox="0 0 92 92" fill="none" xmlns="http://www.w3.org/2000/svg">
<g id="TechVerse orbit emblem">
<path id="Vector" d="M46 84C66.9868 84 84 66.9868 84 46C84 25.0132 66.9868 8 46 8C25.0132 8 8 25.0132 8 46C8 66.9868 25.0132 84 46 84Z" fill="#C5F3FF" stroke-width="1.4" stroke="#245AC4"/>
<path id="Vector_2" d="M46 75C62.0163 75 75 62.0163 75 46C75 29.9837 62.0163 17 46 17C29.9837 17 17 29.9837 17 46C17 62.0163 29.9837 75 46 75Z" fill="#2352C2"/>
<path id="Vector_3" d="M81.6486 21.9547C86.59 29.2805 74.6353 45.9848 54.9471 59.2646C35.2589 72.5444 15.2927 77.3711 10.3514 70.0453C5.41004 62.7195 17.3647 46.0152 37.0529 32.7354C56.7411 19.4555 76.7073 14.6289 81.6486 21.9547Z" stroke-width="3" stroke="#FF795D"/>
<path id="Vector_4" d="M46 29C47.3333 39 53 44.6667 63 46C53 47.3333 47.3333 53 46 63C44.6667 53 39 47.3333 29 46C39 44.6667 44.6667 39 46 29Z" fill="white"/>
<path id="Vector_5" d="M77 28C79.7614 28 82 25.7614 82 23C82 20.2386 79.7614 18 77 18C74.2386 18 72 20.2386 72 23C72 25.7614 74.2386 28 77 28Z" fill="#FFBE4D" stroke-width="1.4" stroke="#173B8A"/>
<path id="Vector_6" d="M17 11C18.3333 14.3333 20.6667 16.6667 24 18C20.6667 19.3333 18.3333 21.6667 17 25C15.6667 21.6667 13.3333 19.3333 10 18C13.3333 16.6667 15.6667 14.3333 17 11Z" fill="#1946A7"/>
</g>
</svg>
<svg preserveAspectRatio="none" overflow="visible" style="display: block;" width="80" height="80" viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
<g id="TechVerse orbit emblem">
<path id="Vector" d="M40 73.0435C58.2494 73.0435 73.0435 58.2494 73.0435 40C73.0435 21.7506 58.2494 6.95652 40 6.95652C21.7506 6.95652 6.95652 21.7506 6.95652 40C6.95652 58.2494 21.7506 73.0435 40 73.0435Z" fill="#C5F3FF" stroke-width="1.4" stroke="#245AC4"/>
<path id="Vector_2" d="M40 65.2174C53.9272 65.2174 65.2174 53.9272 65.2174 40C65.2174 26.0728 53.9272 14.7826 40 14.7826C26.0728 14.7826 14.7826 26.0728 14.7826 40C14.7826 53.9272 26.0728 65.2174 40 65.2174Z" fill="#2352C2"/>
<path id="Vector_3" d="M70.9988 19.091C75.2956 25.4613 64.9002 39.9867 47.7801 51.5344C30.6599 63.0821 13.298 67.2792 9.0012 60.909C4.70439 54.5387 15.0998 40.0133 32.2199 28.4656C49.3401 16.9179 66.702 12.7208 70.9988 19.091Z" stroke-width="3" stroke="#FF795D"/>
<path id="Vector_4" d="M40 25.2174C41.1594 33.913 46.087 38.8406 54.7826 40C46.087 41.1594 41.1594 46.087 40 54.7826C38.8406 46.087 33.913 41.1594 25.2174 40C33.913 38.8406 38.8406 33.913 40 25.2174Z" fill="white"/>
<path id="Vector_5" d="M66.9565 24.3478C69.3578 24.3478 71.3043 22.4012 71.3043 20C71.3043 17.5988 69.3578 15.6522 66.9565 15.6522C64.5553 15.6522 62.6087 17.5988 62.6087 20C62.6087 22.4012 64.5553 24.3478 66.9565 24.3478Z" fill="#FFBE4D" stroke-width="1.4" stroke="#173B8A"/>
<path id="Vector_6" d="M14.7826 9.56522C15.942 12.4638 17.971 14.4928 20.8696 15.6522C17.971 16.8116 15.942 18.8406 14.7826 21.7391C13.6232 18.8406 11.5942 16.8116 8.69565 15.6522C11.5942 14.4928 13.6232 12.4638 14.7826 9.56522Z" fill="#1946A7"/>
</g>
</svg>
<svg preserveAspectRatio="none" overflow="visible" style="display: block;" width="1440" height="396" viewBox="0 0 1440 396" fill="none" xmlns="http://www.w3.org/2000/svg">
<g id="Color ribbons and circuit traces" clip-path="url(#clip0_0_14)">
<g id="Vector">
</g>
<g id="Group">
<path id="Vector_2" opacity="0.44" d="M-148 300H38L226 112H326L138 300L102 336H-148V300Z" fill="#4BA6F4"/>
<path id="Vector_3" opacity="0.62" d="M-100 327H101L237 191H290L150 331L100 381H-100V327Z" fill="#5B65E9"/>
<path id="Vector_4" opacity="0.9" d="M-100 345H95L178 262H210L124 348L80 392H-100V345Z" fill="#FF906F"/>
<path id="Vector_5" d="M-100 355H87L137 305H154L102 357L60 399H-100V355Z" fill="#FFD064"/>
<path id="Vector_6" d="M-40 107H46L71 82H138L164 56H243M-40 126H46L84 89M-40 151H45L81 115H174L199 90" stroke-width="1.4" stroke="#4380DA" stroke-opacity="0.42"/>
<path id="Vector_7" d="M243 59C244.657 59 246 57.6569 246 56C246 54.3431 244.657 53 243 53C241.343 53 240 54.3431 240 56C240 57.6569 241.343 59 243 59Z" fill="#4380DA"/>
<path id="Vector_8" d="M199 93C200.657 93 202 91.6569 202 90C202 88.3431 200.657 87 199 87C197.343 87 196 88.3431 196 90C196 91.6569 197.343 93 199 93Z" fill="#4380DA"/>
<path id="Vector_9" d="M78 178C79.3333 188.667 85.3333 194.667 96 196C85.3333 197.333 79.3333 203.333 78 214C76.6667 203.333 70.6667 197.333 60 196C70.6667 194.667 76.6667 188.667 78 178Z" fill="#FF9B64"/>
<path id="Vector_10" d="M120 139C121.333 145 125 148.667 131 150C125 151.333 121.333 155 120 161C118.667 155 115 151.333 109 150C115 148.667 118.667 145 120 139Z" fill="#3768D2"/>
<path id="Vector_11" d="M203 138C204.333 141.333 206.667 143.667 210 145C206.667 146.333 204.333 148.667 203 152C201.667 148.667 199.333 146.333 196 145C199.333 143.667 201.667 141.333 203 138Z" fill="#557ADB"/>
<path id="Vector_12" d="M27 220L49 189L61 224L27 220Z" stroke-width="2" stroke="#3562CC"/>
</g>
<g id="Group_2">
<path id="Vector_13" opacity="0.44" d="M1588 96H1402L1214 284H1114L1302 96L1338 60H1588V96Z" fill="#4BA6F4"/>
<path id="Vector_14" opacity="0.62" d="M1540 69H1339L1203 205H1150L1290 65L1340 15H1540V69Z" fill="#5B65E9"/>
<path id="Vector_15" opacity="0.9" d="M1540 51H1345L1262 134H1230L1316 48L1360 4H1540V51Z" fill="#FF906F"/>
<path id="Vector_16" d="M1540 41H1353L1303 91H1286L1338 39L1380 -3H1540V41Z" fill="#FFD064"/>
<path id="Vector_17" d="M1480 289H1394L1369 314H1302L1276 340H1197M1480 270H1394L1356 307M1480 245H1395L1359 281H1266L1241 306" stroke-width="1.4" stroke="#4380DA" stroke-opacity="0.42"/>
<path id="Vector_18" d="M1197 337C1195.34 337 1194 338.343 1194 340C1194 341.657 1195.34 343 1197 343C1198.66 343 1200 341.657 1200 340C1200 338.343 1198.66 337 1197 337Z" fill="#4380DA"/>
<path id="Vector_19" d="M1241 303C1239.34 303 1238 304.343 1238 306C1238 307.657 1239.34 309 1241 309C1242.66 309 1244 307.657 1244 306C1244 304.343 1242.66 303 1241 303Z" fill="#4380DA"/>
<path id="Vector_20" d="M1362 218C1360.67 207.333 1354.67 201.333 1344 200C1354.67 198.667 1360.67 192.667 1362 182C1363.33 192.667 1369.33 198.667 1380 200C1369.33 201.333 1363.33 207.333 1362 218Z" fill="#FF9B64"/>
<path id="Vector_21" d="M1320 257C1318.67 251 1315 247.333 1309 246C1315 244.667 1318.67 241 1320 235C1321.33 241 1325 244.667 1331 246C1325 247.333 1321.33 251 1320 257Z" fill="#3768D2"/>
<path id="Vector_22" d="M1237 258C1235.67 254.667 1233.33 252.333 1230 251C1233.33 249.667 1235.67 247.333 1237 244C1238.33 247.333 1240.67 249.667 1244 251C1240.67 252.333 1238.33 254.667 1237 258Z" fill="#557ADB"/>
<path id="Vector_23" d="M1413 176L1391 207L1379 172L1413 176Z" stroke-width="2" stroke="#3562CC"/>
</g>
</g>
<defs>
<clipPath id="clip0_0_14">
<rect width="1440" height="396" fill="white"/>
</clipPath>
</defs>
</svg>
<svg preserveAspectRatio="none" overflow="visible" style="display: block;" width="390" height="405" viewBox="0 0 390 405" fill="none" xmlns="http://www.w3.org/2000/svg">
<g id="Color ribbons and circuit traces" clip-path="url(#clip0_0_14)">
<g id="Vector">
</g>
<g id="Group">
<path id="Vector_2" opacity="0.44" d="M-51.8 105H13.3L79.1 39.2H114.1L48.3 105L35.7 117.6H-51.8V105Z" fill="#4BA6F4"/>
<path id="Vector_3" opacity="0.62" d="M-35 114.45H35.35L82.95 66.85H101.5L52.5 115.85L35 133.35H-35V114.45Z" fill="#5B65E9"/>
<path id="Vector_4" opacity="0.9" d="M-35 120.75H33.25L62.3 91.7H73.5L43.4 121.8L28 137.2H-35V120.75Z" fill="#FF906F"/>
<path id="Vector_5" d="M-35 124.25H30.45L47.95 106.75H53.9L35.7 124.95L21 139.65H-35V124.25Z" fill="#FFD064"/>
<path id="Vector_6" d="M-14 37.45H16.1L24.85 28.7H48.3L57.4 19.6H85.05M-14 44.1H16.1L29.4 31.15M-14 52.85H15.75L28.35 40.25H60.9L69.65 31.5" stroke-width="0.49" stroke="#4380DA" stroke-opacity="0.42"/>
<path id="Vector_7" d="M85.05 20.65C85.6299 20.65 86.1 20.1799 86.1 19.6C86.1 19.0201 85.6299 18.55 85.05 18.55C84.4701 18.55 84 19.0201 84 19.6C84 20.1799 84.4701 20.65 85.05 20.65Z" fill="#4380DA"/>
<path id="Vector_8" d="M69.65 32.55C70.2299 32.55 70.7 32.0799 70.7 31.5C70.7 30.9201 70.2299 30.45 69.65 30.45C69.0701 30.45 68.6 30.9201 68.6 31.5C68.6 32.0799 69.0701 32.55 69.65 32.55Z" fill="#4380DA"/>
<path id="Vector_9" d="M27.3 62.3C27.7667 66.0333 29.8667 68.1333 33.6 68.6C29.8667 69.0667 27.7667 71.1667 27.3 74.9C26.8333 71.1667 24.7333 69.0667 21 68.6C24.7333 68.1333 26.8333 66.0333 27.3 62.3Z" fill="#FF9B64"/>
<path id="Vector_10" d="M42 48.65C42.4667 50.75 43.75 52.0333 45.85 52.5C43.75 52.9667 42.4667 54.25 42 56.35C41.5333 54.25 40.25 52.9667 38.15 52.5C40.25 52.0333 41.5333 50.75 42 48.65Z" fill="#3768D2"/>
<path id="Vector_11" d="M71.05 48.3C71.5167 49.4667 72.3333 50.2833 73.5 50.75C72.3333 51.2167 71.5167 52.0333 71.05 53.2C70.5833 52.0333 69.7667 51.2167 68.6 50.75C69.7667 50.2833 70.5833 49.4667 71.05 48.3Z" fill="#557ADB"/>
<path id="Vector_12" d="M9.45 77L17.15 66.15L21.35 78.4L9.45 77Z" stroke-width="0.7" stroke="#3562CC"/>
</g>
<g id="Group_2">
<path id="Vector_13" opacity="0.44" d="M441.8 300H376.7L310.9 365.8H275.9L341.7 300L354.3 287.4H441.8V300Z" fill="#4BA6F4"/>
<path id="Vector_14" opacity="0.62" d="M425 290.55H354.65L307.05 338.15H288.5L337.5 289.15L355 271.65H425V290.55Z" fill="#5B65E9"/>
<path id="Vector_15" opacity="0.9" d="M425 284.25H356.75L327.7 313.3H316.5L346.6 283.2L362 267.8H425V284.25Z" fill="#FF906F"/>
<path id="Vector_16" d="M425 280.75H359.55L342.05 298.25H336.1L354.3 280.05L369 265.35H425V280.75Z" fill="#FFD064"/>
<path id="Vector_17" d="M404 367.55H373.9L365.15 376.3H341.7L332.6 385.4H304.95M404 360.9H373.9L360.6 373.85M404 352.15H374.25L361.65 364.75H329.1L320.35 373.5" stroke-width="0.49" stroke="#4380DA" stroke-opacity="0.42"/>
<path id="Vector_18" d="M304.95 384.35C304.37 384.35 303.9 384.82 303.9 385.4C303.9 385.98 304.37 386.45 304.95 386.45C305.53 386.45 306 385.98 306 385.4C306 384.82 305.53 384.35 304.95 384.35Z" fill="#4380DA"/>
<path id="Vector_19" d="M320.35 372.45C319.77 372.45 319.3 372.92 319.3 373.5C319.3 374.08 319.77 374.55 320.35 374.55C320.93 374.55 321.4 374.08 321.4 373.5C321.4 372.92 320.93 372.45 320.35 372.45Z" fill="#4380DA"/>
<path id="Vector_20" d="M362.7 342.7C362.233 338.967 360.133 336.867 356.4 336.4C360.133 335.933 362.233 333.833 362.7 330.1C363.167 333.833 365.267 335.933 369 336.4C365.267 336.867 363.167 338.967 362.7 342.7Z" fill="#FF9B64"/>
<path id="Vector_21" d="M348 356.35C347.533 354.25 346.25 352.967 344.15 352.5C346.25 352.033 347.533 350.75 348 348.65C348.467 350.75 349.75 352.033 351.85 352.5C349.75 352.967 348.467 354.25 348 356.35Z" fill="#3768D2"/>
<path id="Vector_22" d="M318.95 356.7C318.483 355.533 317.667 354.717 316.5 354.25C317.667 353.783 318.483 352.967 318.95 351.8C319.417 352.967 320.233 353.783 321.4 354.25C320.233 354.717 319.417 355.533 318.95 356.7Z" fill="#557ADB"/>
<path id="Vector_23" d="M380.55 328L372.85 338.85L368.65 326.6L380.55 328Z" stroke-width="0.7" stroke="#3562CC"/>
</g>
</g>
<defs>
<clipPath id="clip0_0_14">
<rect width="390" height="405" fill="white"/>
</clipPath>
</defs>
</svg>

```
## OUTPUT:
![alt text](image.png)


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
