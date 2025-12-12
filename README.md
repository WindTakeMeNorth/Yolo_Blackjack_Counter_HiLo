# Yolo_Blackjack_Counter_HiLo

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/AI-YOLOv8-magenta.svg)](https://github.com/ultralytics/ultralytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A real-time, computer-vision-based card counting assistant designed for research and educational purposes. This tool utilizes **YOLOv8** for object detection to identify playing cards across **multiple live dealer windows simultaneously**, tracks the Running/True Count using the **Hi-Lo strategy**, and provides betting advice based on the Wonging technique. The program can monitor more than table with mutiple boxes, to avoid the situation that too much useless dealing animation confounds the cards recongnision.

---

## 📸 Demo & Preview

![Application Interface Preview](PLACEHOLDER_IMAGE_URL_HERE)

*Figure 1: The tool monitoring 3 tables simultaneously, showing distinct Real-time Counts (RC), True Counts (TC), and calculated betting advice.*

---

## ✨ Key Features

* **🚀 Real-Time Object Detection:** Powered by `Ultralytics YOLOv8`, optimized with `imgsz=320` for low-latency inference on standard hardware.
* **wm Multi-Table Monitoring:** Uses multi-threading and independent `MSS` screen capture instances to monitor 3+ tables at once without cross-interference.
* **🎯 Dual-ROI System:** Supports defining multiple detection zones per table (e.g., Player Hand + Banker Hand) to ensure all cards are captured accurately.
* **🧠 Hi-Lo Strategy Engine:**
    * Automatically calculates Running Count (RC) and True Count (TC).
    * Adjusts for estimated deck penetration (Standard 8-deck shoe).
    * **Smart Deduplication:** Uses coordinate mapping to prevent counting the same card twice.
* **💰 Betting Advice Overlay:**
    * Implements **Wonging Strategy** (Play only when TC > 1.5).
    * Dynamic betting ramp suggestions (Wait -> Min Bet -> Max Bet).
    * Non-intrusive `Tkinter` overlay that sits on top of game windows.

---
## 📊 Model Performance

The custom YOLOv8 model was trained on a specific dataset of playing cards to handle various lighting conditions, angles, and card designs found in live dealer streams.

### Training Metrics
Below are the key performance indicators from the best training run:

| Metric | Value | Description |
| :--- | :--- | :--- |
| **mAP@50** | **[REPLACE_WITH_MAP50]** | Mean Average Precision at IoU 0.5 (e.g., 0.985) |
| **mAP@50-95** | **[REPLACE_WITH_MAP50-95]** | Strict accuracy metric (e.g., 0.850) |
| **Precision** | **[REPLACE_WITH_PRECISION]** | Accuracy of positive predictions (e.g., 0.96) |
| **Recall** | **[REPLACE_WITH_RECALL]** | Ability to find all cards (e.g., 0.97) |
| **Epochs** | **[REPLACE_WITH_EPOCHS]** | Total training cycles (e.g., 50) |

> *Note: The model achieves high accuracy even with motion blur during dealing animations.*

### Visual Analysis

![Training Graphs](PLACEHOLDER_IMAGE_URL_FOR_RESULTS_PNG)
*Figure 2: Training loss curves and precision-recall metrics over epochs.*

![Confusion Matrix](PLACEHOLDER_IMAGE_URL_FOR_CONFUSION_MATRIX)
*Figure 3: Confusion Matrix showing detection accuracy across different card ranks (2-A).*

---
## 🛠️ Installation

### Prerequisites
* Python 3.8 or higher
* [Git](https://git-scm.com/)

### Steps

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/yolo-blackjack-counter.git](https://github.com/YOUR_USERNAME/yolo-blackjack-counter.git)
    cd yolo-blackjack-counter
    ```

2.  **Install dependencies**
    ```bash
    pip install ultralytics mss numpy opencv-python keyboard tk
    ```

3.  **Model Setup**
    * Ensure you have a trained YOLOv8 model (`.pt` file) capable of detecting playing cards (ranks/suits).
    * Place your weights file in the project directory (e.g., `runs/detect/train8/weights/best.pt`).
    * Update the `LOCAL_MODEL_PATH` variable in `main.py` if necessary.

---

## 🚀 Usage

1.  **Run the main script:**
    ```bash
    python main.py
    ```

2.  **Calibrate Regions (ROIs):**
    The tool will prompt you to draw boxes on your screen for each table.
    * *Prompt:* "Select ROI 1 for Table 1" -> Draw box around Player/Banker cards.
    * *Prompt:* "Select ROI 2 for Table 1" -> Draw box around the Board/Discard area.
    * *Repeat* for Table 2 and Table 3.

3.  **Controls:**
    * **`Q`**: Quit the application safely.
    * **`Reset Button`**: Click the "Reset" button on any overlay window when the dealer shuffles the shoe.

---

## 📈 Strategy & Betting Logic

The current configuration uses an aggressive betting spread designed for a **£100 daily target** with a **£25 base unit**, utilizing the "Wonging" technique (entering only on positive counts).

| True Count (TC) | Advice | Action |
| :--- | :--- | :--- |
| **TC < 1.5** | `WAIT` | Do not bet (or place minimum table bet to hold seat). |
| **TC ≥ 1.5** | `BET: £25` | Entry point. Player has a slight mathematical edge. |
| **TC ≥ 3.0** | `BET: £50` | Advantage increases. Double the unit. |
| **TC ≥ 4.0** | `BET: £75-100` | Significant advantage. Max bet. |

> **Note:** These values can be customized in the `update_ui_loop` function in `main.py`.

---

## ⚠️ Disclaimer

**This project is strictly for EDUCATIONAL and RESEARCH purposes.**

1.  **Terms of Service:** Using automated tools, bots, or assistance software may violate the Terms of Service of online gaming platforms. Use at your own risk.
2.  **No Guarantee:** Card counting provides a long-term mathematical edge but does not guarantee short-term winnings. Variance is inherent in games of chance.
3.  **Liability:** The author is not responsible for any financial losses or account bans incurred while using this software.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
