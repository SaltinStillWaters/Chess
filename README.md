# Chess Application

![Java](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge)
![UI](https://img.shields.io/badge/UI-Swing-blue?style=for-the-badge)
![Pattern](https://img.shields.io/badge/Architecture-MVC-green?style=for-the-badge)

---

# Overview
This is a **Chess Application** created during our **sophomore year**, developed by me and **Rolfdood (Ralph Bello)**.  
It implements all the **basic capabilities of chess**, including:

- Legal move constraints  
- Capturing and piece movement  
- MVC (Model–View–Controller) design pattern  

The project was built using **Java Swing** for the interface and demonstrates the fundamentals of **object-oriented programming** and **game logic** structuring.

---

# Preview

<p align="center">
  <img src="images/1.png" alt="Chess App Start Screen" width="40%">
  <img src="images/2.png" alt="Gameplay Screenshot" width="40%">
</p>

<p align="center">
  <img src="images/3.png" alt="Game Over Screen" width="40%">
</p>
---

# Developers
- **SaltinStillWater (Mychal Pejana)**  
- **[Rolfdood (Ralph Bello)](https://github.com/rolfdood)**  

---

# Technologies Used
- **Language:** Java  
- **GUI Framework:** Swing  
- **Architecture:** MVC (Model–View–Controller)

---

## How to Run
Requires JDK 21+ and Maven.
```bash
mvn package
java -jar target/Chess-1.jar
```

---

# Web version
`web/` is a browser port of this game (plain HTML/JS, same board and piece art).
It keeps the original's rules: piece movement, captures, castling, en passant, auto-queen
promotion, and alternating turns with board flip. Open `web/index.html` through any static server, for example:
```bash
python3 -m http.server -d web   # open http://localhost:8000
```
