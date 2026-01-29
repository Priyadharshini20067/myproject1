# 🕯️ Bridge and Torch Puzzle (Python – Tkinter)

## 📌 Project Overview
This project is an interactive **Bridge and Torch Puzzle** game implemented using **Python and Tkinter**.  
The objective is to move all people from the left bank to the right bank using a torch while minimizing the total crossing time.

The application includes a graphical user interface, animations, multiple difficulty levels, and an automatic optimal solution.

---

## 🎮 Game Rules
- All people start on the **left bank**.
- A **torch is required** to cross the bridge.
- At most **two people** can cross at a time.
- The crossing time equals the **slowest person’s time**.
- One person must return with the torch if others remain.
- The goal is to **minimize total time**.

---

## ⚙️ Features
- 🟢 Easy, Medium, and Hard difficulty levels  
- 🧠 Automatic optimal solution using **A\* search**
- 🎥 Animated character movements
- 🏆 High score tracking
- 🔁 Reset and replay option
- 📜 Move history display

---

## 🛠️ Technologies Used
- Python 3  
- Tkinter (GUI)  
- Heapq and A* algorithm  

---

## 📂 Project Structure
```
Bridge-and-Torch-Puzzle/
│
├── version7.py
├── README.md
```

---

## ▶️ How to Run
1. Install **Python 3.x**
2. Clone the repository:
   ```bash
   git clone https://github.com/your-username/bridge-and-torch-puzzle.git
   ```
3. Navigate to the folder:
   ```bash
   cd bridge-and-torch-puzzle
   ```
4. Run the application:
   ```bash
   python version7.py
   ```

---

## 🧩 Algorithm Used
The optimal solution is computed using the **A\*** search algorithm.  
Each state includes:
- Left bank members  
- Right bank members  
- Torch position  
- Total time  

A heuristic estimates the remaining cost to reach the goal efficiently.

---

## 🎯 Learning Outcomes
- GUI development with Tkinter  
- State-space problem solving  
- Heuristic search (A*)  
- Python event handling and animation  

---

## 📜 License
This project is intended for **educational use**.  
Feel free to use and modify it for learning purposes.
