# Push-Up Analyzer (MediaPipe Pose Estimation) — Session 21

---

> ## 📌 Overview
>
> This project implements **Push-Up exercise detection** using **MediaPipe Pose Estimation**.
> The system counts repetitions, checks body form, and avoids false positives
> by verifying that the user is actually in a push-up position.
>
> The implementation is designed as a **product-oriented prototype**
> with real-time feedback and a clear user interface.

---

> ## ✨ Features
>
> - Real-time pose estimation using webcam
> - Push-Up repetition counting (UP/DOWN state machine)
> - Body form feedback (body alignment)
> - Push-up position gate to prevent false counting
> - Adaptive LEFT/RIGHT body-side selection based on landmark visibility
> - Visual overlay with angles and status

---

> ## 🎥 Demo
>
> **Image**
>
> ![Push-Up Demo](assets/demo.jpg)
>
> **Video**
>
> See `assets/demo.mp4`

---

> ## 🧠 How It Works
>
> ### 1️⃣ Adaptive Body-Side Selection
> The system automatically selects the body side (**LEFT** or **RIGHT**)
> with higher landmark visibility.
> This improves robustness under partial occlusion,
> camera angle changes, and screen-recorded videos.
>
> ---
>
> ### 2️⃣ Push-Up Position Gate
> Repetition counting is enabled only when the user is
> detected to be in a real push-up posture:
>
> - Body is approximately horizontal (shoulder and hip at similar height)
> - Hands are positioned under shoulders
> - Key landmarks are visible
>
> This prevents false positives when the user is sitting or waving arms.
>
> ---
>
> ### 3️⃣ Rep Counting Logic
> Elbow angle is computed using **Shoulder–Elbow–Wrist**:
>
> - Elbow angle < 90° → **DOWN** position
> - Elbow angle > 160° after DOWN → **one repetition counted**
>
> ---
>
> ### 4️⃣ Form Check
> Body alignment is evaluated using **Shoulder–Hip–Knee** angle:
>
> - ≥ 160° → ✅ Good form
> - < 160° → ❌ Bad form (body not straight)

---

> ## ⚙️ Installation
>
> It is recommended to use **Python 3.10**.
>
> Install required dependencies:
>
> ```bash
> pip install -r requirements.txt
> ```

---

> ## ▶️ Run
>
> **Step 1 — Install dependencies**
> ```bash
> pip install -r requirements.txt
> ```
>
> **Step 2 — Open the notebook**
>
> Open and run:
> `Pose_Estimation_PushUp.ipynb`
>
> **Step 3 — Execute**
>
> Run all cells from top to bottom.
>
> Press `q` to quit the webcam window.

---

> ## 📝 Notes
>
> - Best results are obtained using a **side view** camera angle.
> - Ensure the **full body** is visible in the frame.
> - Good lighting improves pose detection accuracy.

---

> ## 🛠 Troubleshooting (VS Code)
>
> If the notebook kernel does not start or the webcam window does not open in **VS Code**,
> install the kernel once using:
>
> ```bash
> python -m ipykernel install --user --name pushup_venv --display-name "Python 3.10 (pushup venv)"
> ```
>
> Then restart VS Code and select the newly created kernel.
>
> **Note:**  
> This step is usually **not required** when running the notebook in Jupyter Notebook
> or other notebook environments.

---

> ## 🎓 Session
>
> This project was implemented as part of  
> **Session 21 – Pose Estimation**.
