# 🧠 YOLO Real-Time Object Detection with Webcam

This project demonstrates **real-time object detection** using a webcam feed and a **YOLOv8** model from the [Ultralytics](https://github.com/ultralytics/ultralytics) library.  
It uses OpenCV to capture video frames and display bounding boxes, class labels, and confidence scores for detected objects.

---

## 🚀 Features🧠 YOLO Real-Time Object Detection with Webcam

This project demonstrates real-time object detection using a webcam feed and a YOLOv8 model from the Ultralytics
 library.
It uses OpenCV to capture video frames and display bounding boxes, class labels, and confidence scores for detected objects.

🚀 Features

Real-time webcam detection using YOLOv8

Bounding boxes with labels and confidence scores

Lightweight model (yolov8n.pt) for faster inference

Customizable confidence threshold and model type

Beginner-friendly, minimal Python code

Supports both CPU and GPU (CUDA) execution

🧩 Requirements

Make sure you have the following installed:

pip install ultralytics opencv-python


If you have a GPU and CUDA installed, you can also install:

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

⚙️ Setup

Clone this repository

git clone https://github.com/<your-username>/yolo-webcam-detection.git
cd yolo-webcam-detection


Download YOLOv8 model
The script will automatically download yolov8n.pt the first time you run it,
or you can manually download it from Ultralytics Models
.

▶️ Usage

Run the script to start real-time detection:

python detect_webcam.py


Press q to exit the webcam window.

🧠 Customization

You can modify parameters inside the script:

Parameter	Description	Default
model_path	Path to YOLO model file	'yolov8n.pt'
conf	Confidence threshold for detection	0.5
device	'cpu' or 'cuda'	'cpu'

Example:

model = YOLO('yolov8s.pt')  # Use a larger model for higher accuracy
results = model.predict(source=0, conf=0.4, show=True)

📸 Example Output

When you run the program, you’ll see your webcam feed with:

Bounding boxes around detected objects

Class name labels (e.g., person, car, dog)

Confidence scores (e.g., 0.92)

🧰 Troubleshooting
Issue	Possible Fix
Webcam not opening	Make sure your webcam index is correct (source=0 or source=1)
Low FPS	Use yolov8n.pt (nano model) or reduce frame size
CUDA not used	Check torch.cuda.is_available() returns True
Missing dependencies	Run pip install -r requirements.txt
🗂️ File Structure
yolo-webcam-detection/
│
├── detect_webcam.py        # Main script
├── requirements.txt         # Dependencies list
├── README.md                # Project documentation
└── yolov8n.pt               # YOLO model (auto-downloaded)
