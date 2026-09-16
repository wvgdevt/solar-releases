# VERSION 0.0.10 Asteroid Belt 
# 🚀 Solar — Development Update

## ✨ New Features & Fixes

### ☄️ Asteroid Fields

* Asteroid field visual effects and minimap representation added
* Asteroids now render above ships and dropped items
* Asteroids now spawn minerals

### 🗺️ Map

* Fixed orbit plotting for dynamic objects
* Selected objects now correctly update their map sprites
* Map dragging now starts only when the initial press occurs inside the map area

### ⚖️ Gameplay & Balance

* Prices and rewards now calculated automatically using balancing formulas
* Overloaded ships can now move slowly

### 🎮 UI

* Minor drag & drop fixes
* Fixed button press handling and animations
* Other buttons remain blocked until the current button action completes, including delayed actions

### 📱 Android

* Added saving of log files
* Added a dialog for exporting logs

## 🔧 Under the Hood

### 🧩 Collections & Memory

* Fully refactored collection iteration using `svector`
* Improved const-correctness for mutable and read-only access, including pointer elements
* Fixed memory cleanup bugs uncovered during refactoring

### 🌌 Game Logic

* Refactored and standardized functions that modify the game world
* Game logic now uses actual delta time instead of a value scaled by 50

### 🎨 UI & Rendering

* Skipped unnecessary calls to empty virtual GUI update functions
* Added a prototype for layer-based global object lighting
* Optimized flight trail tracing

### ⚡ Performance & Networking

* Performance optimizations and testing with 500 asteroids on screen and on the minimap
* Multiple object removals now delivered in a single network event

### 🛠️ Build & Diagnostics

* Refactored the logging system
* Added CMake options for logging, assertions, debug logs, and other diagnostics



# VERSION 0.0.9 Craft
# 🚀 Solar — Development Update

## ✨ New Features

### 📜 UI & Text

* Scrolling text support for item descriptions
* Automatic word wrapping for long text

### 🛰 Stations & Production

* Space station added
* Resource production from other resources
* Item crafting interface implemented
* Crafting system for creating items from resources

### 📦 Planet Storage

* Planet chest/storage interface added
* Drag & drop item and goods transfers between:

  * Inventory ↔ Planet storage
  * Goods ↔ Planet storage

## 🔧 Under the Hood

### 🎮 UI & Rendering

* Buttons now animate immediately on press instead of release
* Intermediate `RenderTarget` system implemented

  * Used for scrolling text and item rendering
* New animation smoothing algorithm

### 🌌 Space Simulation

* New orbit type added:

  * Lagrange point orbits

### 🌐 Networking

* New predicted network events system:

  * Events execute instantly on the client
  * Server only validates/rejects them afterward
* All network events now include unique identifiers

### 📱 Android / SFML

* Fixed Unicode text input on Android with SFML




# VERSION 0.0.8 Goods
# 🚀 Solar — Development Update

## ✨ New Features

### 🛰 Map & Navigation
- Asteroid orbits are now displayed on the map
- Long press on the **Play** button navigates backward in the scene stack (Space ↔ Map)

### 🪐 Planet Economy
- New planet goods interface
- Buying and selling system implemented
- Planet-side goods generation
- Item selling quantity slider added

### 🎒 Inventory
- Drag & drop support added to inventory
- Server-side item transfers between:
  - Planet ↔ Inventory
  - Inventory ↔ Space

### 🎨 UI Improvements
- Buttons unified into a consistent blue color scheme

## 🔧 Under the Hood

- Resource management system (loading and unloading)
- Partial exception handling implementation (coverage expanded, more pending)
- Include refactoring to significantly improve compilation speed
- Server logic implemented for item transfers between planet, inventory, and space
