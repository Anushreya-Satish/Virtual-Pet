# 🐶 Virtual Pet — Feed Chase

A browser-based virtual pet game built with JavaScript, **p5.js**, **p5.play**, and **Firebase Realtime Database**. Restock food supplies, feed Chase, and watch his expression change!

🔗 **[View the Live Demo](https://anushreya-satish.github.io/Virtual-Pet/)**

## 🎮 Controls & Gameplay
* **Feed Chase:** Click **Feed Chase** (`feedDog()`) to decrease food stock by 1 and switch Chase's sprite to a happy state (`Happy Chase.png`).
* **Add Food:** Click **Add Food** (`addFoods()`) to increment `foodS` and update the `Food` stock node in Firebase.
* **Food & Feeding Status:** Displays food inventory (`Food` class) alongside a feeding time label in `draw()`.

## 💡 What I Practiced
* Reading and updating live values (`Food`) in **Firebase Realtime Database** using `.on("value", ...)` and `.update()`.
* Creating interactive DOM buttons in p5.js (`createButton`, `.position()`, `.mousePressed()`) and updating sprite images dynamically.
* Organizing visual food display inside a dedicated `Food` class (`foodObj.display()`, `getFoodStock()`, `updateFoodStock()`).
