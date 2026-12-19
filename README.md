# Improved-Aio-software-for-Thunder
## Overview
An ultra-lightweight, real-time AIO display utility built in **Rust**. It streams live hardware telemetry to your AIO screen and manages your **RGB lighting** without bloat, heavy background services, or unnecessary system overhead.

---

## What’s Better
* **Live Real-Time Refresh:** Updates your AIO display continuously in real time—no manual refresh key needed.
* **Built in Rust:** Native performance and memory safety with minimal background overhead.
* **Tiny Footprint:** App size is roughly **3 MB** and uses only **~6–7 MB of RAM** while running in the background.
* **Minimal Resource Usage:** Relies strictly on a small RAM footprint—no extra background daemons or heavy resource drains.
* **RGB Controls with Auto-Save:** Built-in RGB lighting controls that automatically save your preferences so you don't have to reconfigure them every time.

---

## On-Screen Indicators (Top-Right Corner)
Located in the **top-right corner** of the display—note that the dots are **small and can be hard to notice** at a quick glance:
* **Blue Dot:** Indicates **CPU** is selected as the active hardware source.
* **Red Dot:** Indicates **GPU** is selected as the active hardware source.
* **White Dot:** Appears in the top-right corner alongside the blue or red dot to show that the AIO is displaying **usage** instead of **temperature**.
* **2-Digit "HI" Fallback:** If a value goes above **100** on a **2-digit AIO display**, it shows **`HI`** so numbers don't clip or break layout.

---

## How to Use
1. **Run the App:** Launch the utility and let it run in the background with live real-time display updates.
2. **Switch Between CPU & GPU:** Press **`Alt + F1`** anytime to toggle between **CPU** (blue dot) and **GPU** (red dot) in the top-right corner.
3. **Toggle Usage Mode:** Press **`Alt + F2`** to show or hide the **white dot** in the top-right corner (keep an eye out since it is small), switching the AIO between **temperature** and **usage** for the currently selected component (CPU or GPU).
4. **Customize RGB Lighting:** Adjust your RGB settings directly inside the app—your chosen configuration is automatically saved.
