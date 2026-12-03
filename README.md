<!--
  Profile README for github.com/Brojopriya
  Goes in the PUBLIC repo  Brojopriya/Brojopriya  as README.md.
  Replace YOUR_EMAIL and YOUR_LINKEDIN (or delete those two badges).
-->

<h1 align="center">Hi, I'm Brojopriya Nag 👋</h1>
<h3 align="center">CSE Undergraduate · Full-Stack Developer · ML & Computer Vision · Compilers</h3>

<p align="center">
  <a href="mailto:brojopriyanag@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/brojopriya-nag-5bb135336/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Location-Bangladesh-006A4E?style=for-the-badge" alt="Bangladesh"/>
</p>

---

## About me

I'm a **Computer Science & Engineering** student at the **University of Chittagong**. I like building complete systems, whether that's a full-stack web app with authentication and role-based dashboards, an ML recommendation engine, a computer-vision pipeline, or a compiler written from scratch in C.

- 🔭 **Currently building:** *ThermoSolarGuard*, a computer-vision web app that finds faults in solar panels from thermal images
- 🧠 **Interested in:** full-stack development, applied machine learning, computer vision and systems programming
- 🛠️ **I've shipped:** React/Node apps, Flask, FastAPI and Django apps, Android apps in Java, and a multi-phase compiler
- 🤝 **Open to:** internships, research collaboration and team projects

---

## ⭐ Featured projects

### ☀️ [ThermoSolarGuard](https://github.com/Brojopriya/ThermoSolarGuard): PV fault analysis with thermal imaging
A web app that inspects photovoltaic panels from thermal images and J-V measurements.
- Perspective-corrects the panel from 4 selected corners (**OpenCV**), then grids it 12×12 and flags **hot and cold anomalies** with robust median/MAD (modified z-score) thresholds
- Parses J-V data from CSV/logs and computes **Voc, Isc, Pmpp, fill factor and power loss**, with interactive I-V/P-V curves
- Keeps per-panel analysis history in SQLite and compares two inspections side by side
- **Stack:** Python · FastAPI · OpenCV · NumPy · Plotly · SQLite · pytest

### 🛍️ [BHUMISUTA](https://github.com/Brojopriya/BHUMISUTA): E-commerce store with a hybrid recommender
A full e-commerce site for handmade embroidery products, built as an ML capstone.
- **Hybrid recommendation engine:** content-based (one-hot features + TF-IDF, cosine similarity) blended with **collaborative filtering** (truncated SVD on the user × item interaction matrix)
- Handles **cold start** with a popularity fallback, and retrains automatically after each order
- Cart, checkout with a 30% advance / 70% cash-on-delivery split, order tracking and estimated delivery dates
- **Stack:** Python · Flask · SQLAlchemy · scikit-learn · pandas · SciPy

### 🏥 [MediPortal](https://github.com/Brojopriya/MediPortal): Hospital & healthcare management system
A multi-role platform for patients, doctors, nurses, medical staff and admins.
- Appointments, medical reports and diagnoses, **telemedicine sessions** and PDF report export
- Departments, wards and emergency sectors, plus approval queues and admin analytics
- **Stack:** React · Node.js · Express · MySQL · Sequelize · JWT

### ⚙️ [MiniLang Compiler](https://github.com/Brojopriya/MINICOMPILER_PRV): A compiler from scratch in C
A complete multi-phase compiler for a statically typed, C-like language.
- Lexer (**Flex**), LALR(1) parser (**Bison**), AST, multi-scope symbol table and type checking
- Three-address code generation, **constant folding and dead-code elimination**, and assembly output
- **Stack:** C · Flex · Bison · Make

---

## 📂 More projects

| Project | What it does | Stack |
|---|---|---|
| [Servizo](https://github.com/Brojopriya/Servizo) | Finds and books local technicians by city, area and ZIP code, with technician and admin dashboards | React · Express · MySQL · JWT · Multer |
| [CSECU Association Portfolio](https://github.com/Brojopriya/CSECU_Association_Portfolio) | Club, event and resource management for the CSE CU Association | React · MUI · Express · MySQL · JWT |
| [Online Newspaper](https://github.com/Brojopriya/Online_newspaper) | News portal with categories, search, comments, view counts and newsletter signup | Django · SQLite |
| [Blog Site](https://github.com/Brojopriya/Blog_site-edge-) | Blogging platform with user registration, posts and comments | Django |
| [Android App Collection](https://github.com/Brojopriya/Mobile_App-Java-) | 15+ Android apps: BMI and loan calculators, quiz, charts, slideshows, menus, multi-activity navigation | Java · Android SDK |
| [University Website](https://github.com/Brojopriya/universityweb) | Responsive university site front end | React · CSS |

---

## 🧰 Tech stack

**Languages**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Frameworks & libraries**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Material UI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

**ML, data & computer vision**

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Databases & tools**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Brojopriya&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Brojopriya&layout=compact&hide_border=true" alt="Top languages"/>
</p>

---

<p align="center"><i>From compilers to computer vision: I like building things end to end.</i></p>
