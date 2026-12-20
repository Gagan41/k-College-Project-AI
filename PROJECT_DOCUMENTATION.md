# Smart AI-Based CCTV Attendance Ledger — Technical & Presentation Guide

## 1. Brief Explanation of the Project

**Smart AI-Based CCTV Attendance Ledger** is an automated, anti-spoofed classroom attendance and campus security platform. Instead of manual roll calls or easily proxied RFID/QR-only check-ins, the system uses **live CCTV/webcam feeds** and **multi-angle biometric enrollment** (Front, Left, Right) to detect, verify, and log student attendance in real time.

Key capabilities include:
- **Multi-Angle Student Biometric Enrollment**: Captures Front, Left, and Right face angles, checks pose/clarity in real time, validates liveness, and stores 128-D facial embeddings.
- **Automated Classroom Attendance**: Matches detected faces in classroom camera feeds against enrolled students scoped to the active timetable session, and marks attendance automatically.
- **Multi-Factor Anti-Spoofing & Security Auditing**: Blocks printed paper photos, cutouts, and smartphone/tablet screen replays, logging spoof attempts with snapshot evidence in `security_audit_logs`.
- **Role-Based Access Control (RBAC) & 2FA**: Separate portals and permissions for **Admin**, **Faculty**, and **Student** roles with JWT authentication and optional email OTP 2FA.
- **ID Card QR/Barcode Fallback**: Supports scanning student ID cards via OpenCV QR/Barcode detection when needed.

---

## 2. Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js (`^16.4.1`), React (`19.2.8`), TypeScript (`^5`) | App Router UI, webcam capture, dashboards, role portals |
| **Styling & Charts** | Tailwind CSS (`^4`), Lucide React (`^1.33.0`), Recharts (`^3.10.1`) | Responsive UI components, icons, attendance analytics charts |
| **Backend API** | FastAPI (`>=0.115.0`), Uvicorn, Pydantic v2 (`>=2.9.2`) | REST APIs, request validation, OpenAPI docs |
| **ORM & Database** | SQLAlchemy (`>=2.0.35`), PostgreSQL (Supabase), SQLite | Relational persistence with automatic SQLite fallback |
| **Computer Vision & AI** | OpenCV (`opencv-python-headless >=4.10,<5.0`), NumPy, Pillow | Deep face detection, recognition, anti-spoofing, QR/barcode decoding |
| **Authentication & Security** | Python-JOSE (`HS256` JWT), Passlib + Bcrypt, SMTP Email OTP | Password hashing, stateless JWT sessions, 2FA verification |
| **Media & CDN** | Cloudinary (`cloudinary` Python & JS SDKs) + Local Disk | Student avatar hosting via CDN with local file fallback |
| **Testing** | Pytest, Pytest-Asyncio, HTTPX | Automated unit & API integration testing |

---

## 3. Which Tech Stack Helps Which Features

- **Next.js + React + Tailwind CSS**: Powers all portals (`/login`, `/dashboard`, `/academic`, `/enrollment`, `/attendance`, `/cctv`, `/teacher`, `/timetable`), live browser webcam capture (`canvas.toDataURL`), and real-time pose alignment feedback.
- **Recharts**: Renders attendance trends, analytics, and session summaries in the dashboards.
- **FastAPI + Pydantic**: Exposes modular routers (`/api/auth`, `/api/academic`, `/api/biometrics`, `/api/cctv`, `/api/timetable`, `/api/health`) with automatic schema validation and RBAC dependencies (`require_admin`, `require_faculty_or_admin`).
- **OpenCV DNN (`YuNet` + `SFace`) + NumPy**: Powers `/api/biometrics/check-pose`, `/api/biometrics/enroll`, `/api/biometrics/recognize`, and the background presence engine (`presence_engine.py`).
- **SQLAlchemy + Supabase PostgreSQL / SQLite**: Persists academic structure, timetable schedules, 128-D face embeddings, attendance records, and security audit logs.
- **Cloudinary**: Hosts enrolled student front-side portraits on a CDN (`student.photo_url`) so avatars load reliably across clients.
- **SMTP (`smtp.gmail.com`) + Python-JOSE + Bcrypt**: Handles 6-digit login/reset OTPs, password hashing, and JWT bearer tokens.

---

## 4. Used ML / AI Algorithms & Explanation

### A. Face Detection — **YuNet (`face_detection_yunet_2023mar.onnx`)**
- **What it is**: A lightweight, CNN-based single-stage face detector built into OpenCV (`cv2.FaceDetectorYN`).
- **Why it is used**: Unlike older Haar Cascades, YuNet outputs both the **bounding box** `[x, y, w, h]` and **5 facial landmarks** (right eye, left eye, nose tip, right mouth corner, left mouth corner) plus a confidence score.
- **Optimization**: Oversized images (`max(w, h) > 640`) are downscaled proportionally before running YuNet, and the detected bounding box and landmarks are scaled back to full-resolution coordinates. This speeds up detection and stabilizes receptive-field accuracy.
- **Fallback**: OpenCV **Haar Cascade** (`haarcascade_frontalface_default.xml`) on histogram-equalized grayscale frames if YuNet is unavailable or returns no detections.

### B. Face Recognition — **SFace (`face_recognition_sface_2021dec.onnx`)**
- **What it is**: A deep convolutional neural network (`cv2.FaceRecognizerSF`) trained with sigmoid-constrained hypersphere loss for face verification.
- **Output**: Produces a **128-dimensional L2-normalized embedding vector** (unit length) representing the unique geometry of a person's face.
- **Fallback**: If SFace weights are unavailable, a 128-D **spatial Sobel gradient orientation histogram** (4×4 grid × 8 angle bins) is computed so the vector format remains identical.

### C. Similarity Matching — **Cosine Similarity**
- Because embeddings are L2-normalized, the similarity between two 128-D vectors $A$ and $B$ is computed via dot product / cosine similarity:
  $$\text{similarity}(A, B) = \frac{A \cdot B}{\|A\|\|B\|}$$
- **Threshold**: `SFACE_MATCH_THRESHOLD = 0.40` (tuned above OpenCV's baseline `0.363` for lower false-positive rates in classrooms). Similarity is mapped to a `[0.05 – 0.99]` UI confidence score.

### D. Pose Estimation (3D Yaw Approximation)
- In `/api/biometrics/check-pose`, YuNet's eye and nose landmarks (`x_re`, `x_le`, `x_nt`) compute a normalized horizontal **yaw ratio**:
  $$\text{yaw\_ratio} = \frac{x_{\text{nose}} - \min(x_{\text{re}}, x_{\text{le}})}{|x_{\text{re}} - x_{\text{le}}|}$$
- This guides the student in real time to turn **FRONT** (`0.42–0.58`), **LEFT**, or **RIGHT** during circular biometric onboarding.

---

## 5. How Face Recognition Happens (Step-by-Step)

### Phase 1: Enrollment (`/api/biometrics/enroll`)
1. The frontend captures up to 3 angles (**Front**, **Left**, **Right**) as Base64 JPEG frames (with live `/api/biometrics/check-pose` guidance).
2. The backend decodes each frame with `cv2.imdecode`.
3. `detect_faces_detailed()` locates the primary face bounding box and 5 facial landmarks via **YuNet**.
4. `check_anti_spoofing()` verifies the frame is a live person (blocks paper prints/screens).
5. `extract_face_embedding()` runs `SFace.alignCrop(full_image, face_raw)` using the 5 landmarks to affine-align the face, then extracts and L2-normalizes the **128-D embedding**.
6. Old embeddings for that student are cleared, and the new angle embeddings are saved in `student_face_embeddings`.
7. A clean square portrait from the Front frame is saved locally and uploaded to **Cloudinary**, updating `student.photo_url` and `student.biometric_enrolled = True`.

### Phase 2: Recognition & Attendance (`/api/biometrics/recognize` & `presence_engine.py`)
1. A camera/webcam frame is decoded and passed to `detect_faces_detailed()`.
2. Each detected face undergoes `check_anti_spoofing()`. If a spoof is detected, a `SPOOF_DETECTED` entry is written to `security_audit_logs` with a snapshot proof.
3. For live faces, `extract_face_embedding()` computes the 128-D vector.
4. The vector is compared via **Cosine Similarity** against all enrolled `StudentFaceEmbedding` rows (scoped to the active class/section when a timetable session is active).
5. If `best_sim >= 0.40`, the student is marked recognized and attendance is recorded in `attendance_records`.

---

## 6. How Anti-Spoofing Works

Implemented in `check_anti_spoofing()` (`backend/app/services/biometric_service.py`), the engine normalizes the detected face crop to `128x128` (for scale invariance) and runs **5 complementary computer-vision checks** combined into a weighted `liveness_score` (threshold `< 0.65` = spoof):

1. **Texture Sharpness & Flatness (Laplacian Variance)**:
   - Computes `cv2.Laplacian(gray, cv2.CV_64F).var()` on the `128x128` crop.
   - Very low variance (`< 5.0`) flags flat blank cutouts/paper; mild softness (`5.0–12.0`) applies a small soft penalty (`0.15`) so real smooth-skinned faces still pass; extreme high-frequency noise (`> 1800.0`) flags printer halftones or pixel grids.
2. **Specular Glare & Glass Reflection (HSV)**:
   - Detects pure-white, low-saturation hotspots (`V > 246` and `S < 35`) exceeding `1.8%` of the face area—typical of smartphone glass or glossy photo paper.
3. **Chrominance Dispersion & Dynamic Range (YCrCb & HSV)**:
   - Real human skin exhibits natural `Cr`/`Cb` and saturation variance (`Cr_std`, `Cb_std`, `S_std`). Printed paper and washed-out screens show clamped color gamut or compressed luminance range (`percentile(98) - percentile(2) < 40`).
4. **2D FFT Frequency Analysis (Screen Moiré)**:
   - Transforms the grayscale crop into the frequency domain (`np.fft.fft2`), masks out low frequencies, and checks the **Peak-to-Average Ratio (PAR)** of high-frequency components to catch periodic LCD/OLED subpixel grids.
5. **Perimeter Device Bezel / Paper Border Detection**:
   - Inspects a 25% margin around the face bounding box in the full frame using **Canny edge detection** + **Probabilistic Hough Line Transform (`cv2.HoughLinesP`)** to detect straight horizontal/vertical edges of a phone bezel or paper sheet.

---

## 7. Where Data Is Saved & How

### A. Relational Database (PostgreSQL on Supabase with SQLite Fallback)
Configured in `backend/app/core/database.py`:
- **Primary**: Connects to **Supabase PostgreSQL** via `DATABASE_URL` with SQLAlchemy connection pooling (`pool_size=10`, `max_overflow=20`, `connect_timeout=3`).
- **Fallback**: If the primary PostgreSQL host is unreachable, it automatically falls back to local **SQLite** (`backend/attendance.db`).

Core tables:
- **Users & Auth**: `users` (email, Bcrypt `hashed_password`, `role`, `is_active`, `is_verified`)
- **Academic Structure**: `students`, `faculty`, `subjects`, `courses`, `course_sections`, `classrooms`, `enrollments`
- **Biometrics & Security**:
  - `student_face_embeddings`: Stores `student_id`, JSON-serialized **128-float embedding** (`Text`), `quality_score`, `liveness_score`, and `is_primary`.
  - `security_audit_logs`: Stores `event_type` (`SPOOF_DETECTED`, `OCCLUDED_EXIT_FLAGGED`, `BARCODE_FALLBACK_USED`, `UNAUTHORIZED_ENTRY`), `camera_id`, `student_id`, `photo_proof_path`, `details`, and `timestamp`.
- **Attendance & CCTV**: `cameras`, `timetables`, `class_sessions`, `attendance_records`, `system_settings`.

### B. Images & Media Storage
- **Local Disk**: Front-facing student portraits are written to `backend/uploads/student_photos/student_<id>.jpg` and served via `/api/academic/students/<id>/photo`.
- **Cloudinary CDN**: Uploaded via `cloudinary_service.py` so `student.photo_url` points to a fast CDN URL when configured.
- **In-Memory OTP Cache**: 6-digit email OTPs are stored temporarily with expiry (`OTP_EXPIRE_MINUTES = 5`) in `email_service.py`.

---

## 8. Potential Presentation / Viva Questions & Answers

1. **Why did you choose YuNet + SFace over Haar Cascades or Dlib?**
   - Haar Cascades only give bounding boxes and struggle with lighting and head angles. YuNet is a modern ONNX CNN that provides both bounding boxes and 5 facial landmarks for affine alignment (`alignCrop`), while SFace produces compact 128-D embeddings that run fast on CPU without requiring heavy GPU dependencies or Dlib C++ compilation.

2. **How do you prevent someone from holding up a photo or phone screen to mark proxy attendance?**
   - Every enrollment and recognition frame passes through our 5-layer `check_anti_spoofing()` engine (Laplacian texture variance, HSV specular glare, YCrCb/HSV color gamut & dynamic range, 2D FFT screen moiré, and Canny + HoughLinesP bezel detection). Spoof attempts are rejected and logged in `security_audit_logs`.

3. **How do you handle a student turning their head or wearing glasses?**
   - During enrollment, we capture **3 angles (Front, Left, Right)** guided by landmark-based yaw estimation (`/api/biometrics/check-pose`). Each angle is stored as its own 128-D embedding in `student_face_embeddings`, and recognition matches against the highest cosine similarity across all stored angles.

4. **Why store 128-D embeddings as JSON in SQL instead of raw images?**
   - Matching 128-D float vectors in memory takes microseconds per comparison, avoids re-running the CNN on every enrolled student during live CCTV frames, and protects privacy by not needing raw biometric photos for matching.

5. **What happens if the cloud database (Supabase) or Cloudinary is offline?**
   - `database.py` automatically falls back to a local SQLite database (`attendance.db`), and student photos fall back to local disk storage (`backend/uploads/student_photos/`) served by the FastAPI backend.

6. **How does the system handle multiple classes or rooms at the same time?**
   - Cameras are mapped to classrooms (`cameras.classroom`), and recognition scopes candidate embeddings to students enrolled in the active `class_session` / `timetable` for that room, reducing both search space and false matches.

7. **What are the limitations of the current system, and how could it be improved?**
   - *Limitation*: Heuristic anti-spoofing can be sensitive to extreme lighting, and SFace (128-D) has lower separation than larger 512-D models on distant/crowded CCTV feeds.
   - *Future Upgrade*: Plug in a dedicated lightweight CNN liveness model (e.g., **MiniFASNetV2 ONNX**) via `cv2.dnn` and/or upgrade to **InsightFace (RetinaFace + ArcFace 512-D)** with `pgvector` for large-scale vector indexing.
