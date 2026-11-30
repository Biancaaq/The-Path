<img src="assets/header.svg" alt="The Path" width="100%">

<div align="center">

**A console strategy game about a traveller's road to the city of their dreams.**

![C++23](https://img.shields.io/badge/C%2B%2B23-4c2a85?style=flat-square&logo=cplusplus&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-4c2a85?style=flat-square&logo=cmake&logoColor=white) ![nlohmann/json](https://img.shields.io/badge/nlohmann%2Fjson-4c2a85?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-4c2a85?style=flat-square&logo=githubactions&logoColor=white)

</div>

## ✦ The journey

Cross **21 road segments, 3 rivers and 3 main camps** to reach the final city, while managing energy, backpack weight, equipment, money and luck.

- 🎒 Random loot and a weight-limited backpack
- 🔨 Crafting in camps, with recipes loaded from JSON
- 🧥 Upgradable equipment
- 💰 Selling loot at camp
- ⭐ A chance to start as a *SuperPlayer* with custom stats

*The game's interface is in Romanian.*

## ✦ Under the hood

Class hierarchies and polymorphism · a class template (`Bonus<T>`) · Singleton (`Meniu`) · factory methods (`LootFactory`) · custom exceptions · smart pointers

## ✦ Run it

Requires a recent C++ compiler and CMake 3.26+.

```bash
git clone https://github.com/Biancaaq/Proiect-POO.git
cd Proiect-POO
cmake -S . -B build
cmake --build build
cd resurse && ../build/oop       # run from here so retete.json is found
```

With Visual Studio, the executable is in `build/Debug/`.

## ✦ Credits

University project for the Object-Oriented Programming course. Uses [nlohmann/json](https://github.com/nlohmann/json).

---

<div align="center"><sub>✦ part of <a href="https://github.com/Biancaaq">Bianca's</a> little universe ✦</sub></div>
