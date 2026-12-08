# ROBOT-3D-Autonomous-Navigator
3D AI autonomous robot navigation simulator built with Python &amp; PyBullet featuring 3D LiDAR mapping, A path planning, and natural-language room commands.
# 🤖 ROBOT-3D-Autonomous-Navigator

An AI-powered 3D autonomous mobile robot navigation simulator built in Python using **PyBullet**. The robot parses multi-stop natural-language room instructions (such as *"go to kitchen then bedroom then living room"*) or custom `.obj` 3D floorplans, scans obstacles using 3D LiDAR raycasting, and executes collision-free trajectories via A* pathfinding.

## 🎥 Live Simulation Demo
![RoboBoy 3D Autonomous Navigation Demo](roboboy_apartment.gif)

*(Note: Upload `roboboy_apartment.gif` from Google Colab to this repository to display the live simulation preview above.)*

---

## ✨ Key Features
- **3D LiDAR Occupancy Mapping:** Uses batch raycasting (`p.rayTestBatch`) to scan custom `.obj` 3D meshes or furnished multi-room apartments into a safety-padded occupancy grid.
- **8-Directional A* Path Planning:** Computes optimal, corner-safe routes through doorways and around household furniture.
- **Multi-Stop Natural-Language Command Parser:** Understands sequential room commands (`kitchen`, `bedroom`, `living room`, `dining`, `home`), coordinate targets, and speed modifiers (`turbo`).
- **Headless Telemetry Rendering:** Outputs animated GIF/MP4 simulations with an OpenCV HUD displaying real-time task status, target zone, and `(x, y)` coordinates.

---

## 🛠️ Tech Stack
- **3D Physics & Simulation:** PyBullet
- **AI & Path Planning:** Python, NumPy, A* Search (`heapq`)
- **Computer Vision & Telemetry:** OpenCV, ImageIO

---

## 🚀 How to Run (Google Colab)
1. Open `RoboBoy_3D_Simulator.ipynb` in **Google Colab** (click the **"Open in Colab"** badge inside the notebook).
2. Install dependencies:
   ```bash
   pip install pybullet imageio imageio-ffmpeg numpy opencv-python
   ```
3. *(Optional)* Upload any custom 3D room mesh named `room.obj` to the Colab session files.
4. Edit `USER_COMMAND` (e.g., `"go to kitchen then bedroom then living room"`) and run the cell.

---

## 👥 Team & Contributors
- **[Madhunisha](https://github.com/madhunisha31)** – *3D Environment Modeling, A* Pathfinding & LiDAR Mapping*
- **[Agalya S](https://github.com/AgalyaS1757)** – *Natural-Language Command Parser, Telemetry HUD & Simulation Testing*
