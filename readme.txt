🧠 AI-Powered Entrance Monitoring & People Counting

An AI-driven real-time people counting system that detects and tracks individuals entering or exiting through a defined entrance using YOLOv8 and OpenCV.
This project helps automate crowd analytics, retail monitoring, or access management.

🚀 Features:
🎯 Real-time person detection & tracking using YOLOv8
🔄 Automatic IN / OUT counting based on movement direction
🧩 Customizable counting line placement
💾 Saves output video with live bounding boxes and counts
⚡ Lightweight and runs efficiently on CPU or GPU

🧰 Tech Stack:
YOLOv8 (Ultralytics)
OpenCV
Python 3.10+
PyTorch

▶️ Usage:
Place your input video in the project directory.
Update the video path in the code:
cap = cv2.VideoCapture("path_to_your_video.mp4")


Run the script:
python main.py
Press ‘q’ to stop execution.

The output video is saved as:
AI-Powered Entrance Monitoring & People Counting.mp4

📊 Output Example
People entering → ✅ IN count increases
People exiting → ❌ OUT count increases
Each person is tracked with a unique ID and bounding box.

📄 Requirements

See requirements.txt
 for all dependencies.

💡 Future Enhancements
Support multiple entrances or zones
Integration with CCTV feeds
Dashboard for analytics visualization

👨‍💻 Author
Syed Omer Hussaini
farazhussaini124@gmail.com
https://www.linkedin.com/in/syed-omer-hussaini-b023437a/
📍 Hyderabad, India