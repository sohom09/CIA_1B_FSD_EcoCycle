# EcoCycle – Interactive E-Waste Recycling Portal

A modern, highly interactive, and responsive web application prototype designed to streamline electronic waste collection and reward responsible recycling. This project serves as a comprehensive demonstration of Full Stack Development (FSD) front-end concepts learned in Unit 1 and Unit 2 of the MCA curriculum.

## 🔗 Live Prototype Links
* **Landing Page**: [index.html](index.html)
* **User Portal & Dashboard**: [portal.html](portal.html)

---

## 🌟 Key Features Implemented

### 🔑 1. User Authentication (Login & Registration)
* **Semantic Forms**: Full implementation of semantic HTML5 forms (`<form>`, `<fieldset>`, `<legend>`, `<label>`).
* **Real-time Client-Side Validation**: 
  * Strict pattern matching using Regular Expressions (RegExp) for email validation.
  * 10-digit limit checks for contact phone numbers.
  * Validation rules for password length and confirm-password matches.
* **Password Strength Meter**: A dynamic strength meter that analyzes character subsets (length, casing, digits, special characters) and displays a responsive color-coded visual indicator.
* **Visibility Toggles**: Live password reveal/hide buttons for enhanced user convenience.

### 📊 2. User Recycling Dashboard
* **Dynamic Profiles**: Personalization welcoming users, calculating level categories based on contributions, and presenting real-time stats.
* **Recycling Metrics Tracker**: Displays **Pickups Scheduled**, **Eco-Points Earned**, **Carbon Offset (kg)**, and **Impact Tier status** (Bronze, Silver, Gold, Platinum).

### 📅 3. Doorstep Pickup Scheduler Form
* Integrated selector for e-waste categories (laptops, mobile phones, batteries) with varying point scales.
* Date-picker limits set dynamically so scheduling can only occur from the next day forward.

### 📁 4. Drag & Drop Upload & File API
* Built an interactive dashed file-drop container supporting both dragging files and file dialog browsing.
* Implements the **HTML5 File API** and **FileReader** to read uploaded photos, render a thumbnail preview, extract file name/size metadata, and auto-apply a **+50 Eco-Point photo bonus**.

### 💾 5. LocalStorage API Persistence
* Simulates a local relational database:
  * Restores user profiles and registration databases.
  * Preserves user logging status (auto-login sessions).
  * Stores individual pickup schedules mapped strictly to the logged-in user.

### 🎨 6. HTML5 Canvas Certificate Generator
* Draws a dynamic, customized recycling certificate programmatically using vector coordinates, text alignment, and green-gold themed borders.
* Generates user metrics (name, points, date, offset) onto the frame canvas and triggers an instant PNG image file download.

### 📍 7. Geolocation API locator
* Leverages `navigator.geolocation` to capture user coordinates.
* Uses the mathematical **Haversine formula** in JavaScript to compute distances to local recycling drop-off centers and lists centers sorted by proximity.
* Gracefully falls back to pre-calculated default hubs if location permission is denied.

### 🔔 8. Notifications API
* Triggers a system push notification alert upon scheduling confirmation if browser permissions are granted.

---

## 📂 Repository File Directory

* `index.html` - The main EcoCycle landing page.
* `portal.html` - The core User Recycling Portal (Login, Register & Dashboard).
* `canvas.html` - Independent Canvas API demo.
* `localstorage.html` - Independent LocalStorage API demo.
* `dragdrop.html` - Independent Drag & Drop API demo.
* `fileapi.html` - Independent File API upload demo.
* `geolocation.html` - Independent Geolocation distance locator demo.
* `notifications.html` - Independent Web Notifications API demo.
* `video.html` / `audio.html` - Multimedia audio/video player API showcase.
* `clipboard.html` - Clipboard copy-paste helper utility.
* `websocket.html` - Live chat WebSocket connection simulation.

---

## 🚀 How to Run the Project

1. Clone or download this repository:
   ```bash
   git clone https://github.com/sohom09/CIA_1B.git
   ```
2. Open either `index.html` or `portal.html` directly in any modern web browser.
3. No compilation, external node packages, or server dependencies are required!
