# Computer-Vision-Perception-Lab-OpenCV-YOLO
This project is a computer vision lab focused on AI and robotics perception. The goal was to build a step-by-step visual perception pipeline using Python, OpenCV, and YOLO.

The lab starts with basic webcam access and gradually moves into image preprocessing, feature extraction, motion detection, color tracking, and AI-powered object detection.

The main purpose of this project was not just to make the webcam work. It was to understand how a robot or intelligent system can take in visual information from the real world and turn that information into useful decisions.

Project Goal

Build a real time computer vision pipeline that demonstrates how machines can:

Access a camera sensor
Process live image frames
Simplify visual data
Detect edges and structure
Identify motion
Track a colored object
Recognize objects using an AI model

This project connects directly to robotics perception because cameras are one of the most common sensors used by robots, drones, autonomous vehicles, smart home systems, and security devices.

Technologies Used
Python
OpenCV
NumPy
Ultralytics YOLO
VS Code
PowerShell
Webcam / USB camera
Repository Structure
Computer-Vision-Perception-Lab/
├── src/
│   ├── camera_test.py
│   ├── motion_detection.py
│   ├── color_tracking.py
│   └── yolo_webcam_detection.py
│
├── screenshots/
│   ├── 01-project-folder-structure.png
│   ├── 02-opencv-installed.png
│   ├── 03-camera-test-code.png
│   ├── 04-live-webcam-feed.png
│   ├── 05-grayscale-code.png
│   ├── 06-original-and-grayscale-feed.png
│   ├── 07-edge-detection-code.png
│   ├── 08-edge-detection-output.png
│   ├── 09-motion-detection-code.png
│   ├── 10-motion-detected-live-feed.png
│   ├── 11-motion-mask-output.png
│   ├── 12-color-tracking-code.png
│   ├── 13-green-object-tracking.png
│   ├── 14-green-mask-output.png
│   ├── 15-yolo-installation.png
│   ├── 16-yolo-code.png
│   ├── 17-yolo-person-detection.png
│   ├── 18-yolo-object-detection-example-one.png
│   └── 19-yolo-object-detection-example-two.png
│
├── notes/
│
└── README.md
Setup
1. Create the Project Folder
cd Desktop
mkdir Computer-Vision-Perception-Lab
cd Computer-Vision-Perception-Lab
mkdir src
mkdir screenshots
mkdir notes

<img width="1365" height="718" alt="Screenshot 2026-06-10 134200" src="https://github.com/user-attachments/assets/91b8528b-d1f8-4659-8b3b-fdab9bb03521" />


2. Create and Activate the Virtual Environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

The virtual environment keeps the Python packages for this project isolated from the rest of the system.

3. Install OpenCV
pip install opencv-python

Verify the installation:

python -c "import cv2; print(cv2.__version__)"

<img width="674" height="331" alt="Screenshot 2026-06-10 130812" src="https://github.com/user-attachments/assets/572e3381-cfd2-4cfe-b0d7-dc02f0c632d4" />


Phase 1: Webcam Capture

The first phase of the lab focused on connecting to the webcam and displaying a live video feed.

File:

src/camera_test.py

Basic webcam capture code:

import cv2

camera = cv2.VideoCapture(0)

while True:
    success, frame = camera.read()

    if not success:
        print("Failed to access camera.")
        break

    cv2.imshow("Computer Vision Lab", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

camera.release()
cv2.destroyAllWindows()

Run the file:

python .\src\camera_test.py

The 0 in cv2.VideoCapture(0) tells OpenCV to use the default camera. In most cases, this is the internal webcam. If using an external USB webcam, the index may need to be changed to 1 or 2.

What I Learned

A camera acts as a sensor. In robotics, the first step in visual perception is getting reliable input from the environment. Before a robot can detect objects, follow movement, or make decisions, it needs access to a working camera feed.

<img width="1366" height="768" alt="Screenshot 2026-06-10 123002" src="https://github.com/user-attachments/assets/2da29892-9bbe-4b98-8ce8-82ff549d2d52" />


<img width="1204" height="550" alt="Screenshot 2026-06-10 122503" src="https://github.com/user-attachments/assets/51918025-05cb-497e-8523-3d632c65519e" />


Phase 2: Grayscale Processing

After confirming that the webcam worked, the next step was converting the live camera feed into grayscale.

Updated file:

src/camera_test.py

Key line:

grayscale = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
Why Grayscale Matters

A color image contains three channels: blue, green, and red. A grayscale image reduces that down to one brightness value per pixel.

This makes the image easier and faster to process.

In robotics, a system does not always need to know that a wall is tan, blue, or white. Sometimes it only needs to know:

Something is there.

Grayscale processing helps simplify the scene while preserving useful structure.

<img width="1366" height="768" alt="Screenshot 2026-06-10 123416" src="https://github.com/user-attachments/assets/5ba8b236-8ab7-45b6-b10f-74af72ce861e" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 123057" src="https://github.com/user-attachments/assets/daa3ecf6-df7a-4533-be94-51620e7b0ab1" />


Phase 3: Edge Detection

The next phase used Canny edge detection to identify boundaries and structure in the camera feed.

Updated file:

src/camera_test.py

Key line:

edges = cv2.Canny(grayscale, 100, 200)
What Edge Detection Does

Edge detection highlights areas where brightness changes sharply. These changes often represent object boundaries, walls, corners, doorways, hands, furniture, or other visible structures.

This is an important computer vision concept because the system is no longer just displaying an image. It is extracting useful features from that image.

Robotics Connection

A robot may not understand what an object is yet, but edge detection helps it understand that structure exists in the environment.

For example:

A doorway has edges
A table has edges
A box has edges
A wall has edges

This helps move the system from raw visual input toward environmental understanding.

<img width="669" height="238" alt="Screenshot 2026-06-10 134928" src="https://github.com/user-attachments/assets/14aa467e-e4e4-43fb-9b84-a13e6e189b7e" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 123704" src="https://github.com/user-attachments/assets/88ddbb76-2087-499e-ac8e-8f7238053a30" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 123816" src="https://github.com/user-attachments/assets/cf6b1e58-b022-48e8-ac89-cc40c528fa67" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 123751" src="https://github.com/user-attachments/assets/47d055c1-b7bc-454a-b168-24f4af00be39" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 123618" src="https://github.com/user-attachments/assets/57fe7a6f-5f6b-42c5-9339-0504bb5e58da" />


Phase 4: Motion Detection

The motion detection phase compared consecutive frames to detect meaningful changes in the environment.

File:

src/motion_detection.py

Key concepts used:

difference = cv2.absdiff(previous_frame, gray_current)
_, threshold = cv2.threshold(difference, 25, 255, cv2.THRESH_BINARY)
motion_pixels = cv2.countNonZero(threshold)
What Motion Detection Does

Motion detection works by comparing a previous frame to the current frame. If enough pixels have changed, the program treats it as movement.

This created a simple decision system:

Previous Frame
    ↓
Current Frame
    ↓
Compare Difference
    ↓
Enough Change?
    ↓
Motion Detected
What I Observed

The motion detector worked, but it was sensitive. Small movements, lighting changes, and camera noise could trigger detection.

That was an important lesson. Real perception systems have to balance:

Too sensitive → false positives
Too strict → missed events
Robotics Connection

Motion detection is useful for:

Security robots
Smart cameras
Warehouse monitoring
Wildlife cameras
Basic intrusion detection
Human presence detection

This phase showed that perception systems do not just observe the world. They also have to decide what changes matter.

<img width="1366" height="768" alt="Screenshot 2026-06-10 125646" src="https://github.com/user-attachments/assets/4157e869-d63d-43c1-b6fd-b5b5969c16ee" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 125005" src="https://github.com/user-attachments/assets/e00df068-4f86-4453-8a9f-7791c3baf14d" />

Phase 5: Color Tracking

The color tracking phase used HSV color segmentation to detect and track a green object.

File:

src/color_tracking.py

Key lines:

hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)

lower_green = np.array([35, 80, 80])
upper_green = np.array([85, 255, 255])

mask = cv2.inRange(hsv, lower_green, upper_green)
Why HSV Was Used

HSV stands for:

Hue        = color type
Saturation = color strength
Value      = brightness

HSV is useful because it makes it easier to isolate a specific color compared to normal BGR or RGB values.

The program created a mask where:

White = green detected
Black = ignored

Then it found contours, selected the largest green object, drew a bounding box around it, and marked its center point.

Robotics Connection

Color tracking is a classic robotics perception technique.

A robot could use this logic to:

Follow a colored object
Track a ball
Sort colored items
Dock using a visual marker
Center itself on a target

This phase answered the question:

Where is the object I care about?

<img width="1366" height="768" alt="Screenshot 2026-06-10 125631" src="https://github.com/user-attachments/assets/ca2f6933-4864-48f2-883a-b3bf000193a6" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 125804" src="https://github.com/user-attachments/assets/4db38566-ec82-4439-aad0-307d27a324c3" />


Phase 6: AI Object Detection with YOLO

The final phase added AI-powered object detection using YOLO.

File:

src/yolo_webcam_detection.py

Installation:

pip install ultralytics

Basic YOLO webcam detection code:

from ultralytics import YOLO
import cv2

model = YOLO("yolov8n.pt")

camera = cv2.VideoCapture(0)

while True:
    success, frame = camera.read()

    if not success:
        print("Failed to access camera.")
        break

    results = model(frame)

    annotated_frame = results[0].plot()

    cv2.imshow("YOLO Object Detection", annotated_frame)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

camera.release()
cv2.destroyAllWindows()

Run the file:

python .\src\yolo_webcam_detection.py
What YOLO Added

The earlier phases used classical computer vision. In those phases, I manually defined the rules:

Find edges.
Find motion.
Find green.

YOLO is different. YOLO uses a pretrained AI model to identify object categories.

Instead of only asking:

Where is the green object?

YOLO can attempt to answer:

What object is this?

Examples include:

Person
Cup
Cell phone
Dog
Laptop

What I Observed

YOLO successfully detected several objects in real time. However, the detections were not always perfect.

Some objects were misclassified depending on:

Angle
Lighting
Distance from the camera
Whether the object was partially visible
Whether the person holding the object dominated the frame
Whether the object existed in the model's trained categories

This was an important lesson: AI object detection is probabilistic. The model is not claiming absolute truth. It is making predictions based on patterns learned during training.

Robotics Connection

YOLO-style object detection is used in modern robotics systems where the robot needs semantic understanding.

Instead of only detecting movement or color, the robot can begin identifying object types:

Person detected
Cup detected
Phone detected

This is useful for:

Autonomous robots
Service robots
Drone perception
Security systems
Warehouse automation
Human-robot interaction

<img width="1073" height="717" alt="Screenshot 2026-06-10 135852" src="https://github.com/user-attachments/assets/a53e2cf4-50da-4f90-9326-1fb035fb9a1e" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131709" src="https://github.com/user-attachments/assets/781bd849-977d-43d3-8caf-1a695d78e1c7" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131516" src="https://github.com/user-attachments/assets/fec38743-0898-4361-9f6f-85e21d588f9e" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131107" src="https://github.com/user-attachments/assets/14429696-8007-4862-9682-ecc05cc56947" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131147" src="https://github.com/user-attachments/assets/c1f5effe-694f-4665-8dd1-39b864b4d647" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131553" src="https://github.com/user-attachments/assets/27069850-fcff-4cb1-9447-e2efe18a5fcb" />

<img width="1366" height="768" alt="Screenshot 2026-06-10 131852" src="https://github.com/user-attachments/assets/36e2cba6-c4e7-49d1-863e-6d066008da4c" />

Classical Vision vs AI Vision

This project helped show the difference between classical computer vision and AI-based computer vision.

Classical Computer Vision

Examples from this project:

Grayscale conversion
Edge detection
Motion detection
Color tracking

In classical vision, the programmer defines the rules.

Strengths:

Fast
Explainable
Lightweight
Good for controlled environments

Limitations:

Can break when lighting or conditions change
Often needs manual tuning
Does not truly understand object categories
AI-Based Computer Vision

Example from this project:

YOLO object detection

With AI vision, the model learns patterns from training data and uses those patterns to make predictions.

Strengths:

Can detect many object categories
Handles more variation than simple rule-based methods
Better suited for real-world object recognition

Limitations:

Not always correct
Depends on training data
Can be affected by angles, lighting, and partial visibility
More computationally demanding

Key Lessons Learned:

1. Cameras Are Sensors

A webcam is not just a display tool. In robotics, it acts as a sensor that provides raw environmental data.

2. Raw Images Need Processing

Raw camera input is too complex by itself. Techniques like grayscale conversion, edge detection, and masking help extract useful information.

3. Perception Systems Require Trade-Offs

Motion detection and object detection both showed that perception systems need tuning.

Too sensitive:

More false positives

Too strict:

More missed detections

4. Classical Vision Is Still Useful

Even with AI available, classical computer vision is still valuable. It is fast, explainable, and useful when the environment is controlled.

5. AI Detection Is Powerful but Not Perfect

YOLO was able to detect objects in real time, but the results changed depending on angle, lighting, and object visibility.

That made the project more realistic. Real AI systems do not produce perfect truth. They produce predictions.

Robotics Perception Pipeline

This project followed a progression similar to how a robotics perception system might evolve:

Camera Input
    ↓
Frame Capture
    ↓
Image Preprocessing
    ↓
Feature Extraction
    ↓
Motion Awareness
    ↓
Object Localization
    ↓
AI Object Recognition

Each phase added a new layer of perception.

What This Project Demonstrates

This project demonstrates beginner-level experience with:

Python scripting
OpenCV camera capture
Real-time image processing
Computer vision fundamentals
Motion detection
HSV color segmentation
Contour detection
AI object detection with YOLO
Basic robotics perception concepts
Testing and evaluating computer vision behavior
Future Improvements

Possible future improvements include:

Testing with an external USB webcam
Adding confidence thresholds for YOLO detections
Logging detected objects to a file
Using object detection to trigger actions
Connecting perception output to a robot or RC car
Adding servo control for object tracking
Training a custom YOLO model
Comparing YOLOv8, YOLOv9, YOLOv10, or newer models
Testing object detection on a Raspberry Pi or Jetson Nano
Adding depth sensing with stereo cameras or LiDAR
Final Reflection

This lab helped me understand computer vision as a step-by-step perception system rather than a single feature.

The biggest takeaway was seeing the difference between:

Classical vision: I define the rule.
AI vision: The model predicts the object.

The classical OpenCV sections helped me understand how images can be simplified, processed, and analyzed. The YOLO section showed how modern AI models can take perception further by identifying object categories in real time.

This project gave me a stronger foundation for future work in robotics, AI perception, drones, smart cameras, and autonomous systems.
