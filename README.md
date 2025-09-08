# Face Detection System

A simple Python-based face detection application using OpenCV and Haar cascades.

## Description

This project captures video from your webcam, detects faces in real-time, and draws green rectangles around detected faces. It uses OpenCV's Haar cascade classifier for face detection.

## Requirements

- Python 3.x
- OpenCV (cv2)
- Webcam

## Installation

1. Install Python from [python.org](https://www.python.org/downloads/).

2. Install OpenCV using pip:
   ```
   pip install opencv-python
   ```

3. Ensure your webcam is connected and accessible.

## Usage

1. Run the script:
   ```
   python main.py
   ```

2. A window titled 'video_live' will open showing the live video feed with detected faces highlighted.

3. Press 'q' to quit the application.

## Notes

- The Haar cascade XML file path is hardcoded to a specific location. You may need to adjust it based on your OpenCV installation.
- The script sets the video resolution to 1280x720. You can modify this if needed.

## License

This project is licensed under the MIT License.
