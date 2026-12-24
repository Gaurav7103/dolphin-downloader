🐬 Dolphin Video Downloader

Dolphin Video Downloader is a Python-based web application developed using Flask and yt-dlp. It allows users to analyze online video links, view video information, select download quality, and download videos or audio directly through a simple web interface.

The application provides video and audio downloading functionality with automatic file handling and support for different video quality preferences.

✨ Features

- Video URL Analysis: Extracts video title, uploader/channel name, and thumbnail.
- Multiple Video Qualities: Provides quality options including 144p, 240p, 360p, 480p, 720p, and 1080p.
- Video Download: Downloads videos in MP4 format when a suitable format is available.
- Audio Download: Supports downloading the best available audio stream.
- Automatic File Management: Creates and manages a dedicated downloads folder.
- Flask Backend: Handles URL analysis and download requests through API endpoints.
- Error Handling: Handles missing URLs and invalid or private video links.
- Single Video Downloads: Prevents playlist downloads by default.

🛠️ Technologies Used

- Python
- Flask
- yt-dlp
- HTML
- REST API
- JSON

⚙️ How It Works

1. User enters an online video URL.
2. The application analyzes the URL using yt-dlp.
3. Video information and available quality options are returned.
4. User selects video or audio download mode.
5. Flask processes the download request.
6. The downloaded file is sent to the user.

📂 Project Structure

dolphin-downloader/
│
├── app.py
├── index.html
├── downloads/
└── requirements.txt

🚀 Installation & Setup

git clone https://github.com/Gaurav7103/dolphin-downloader.git

cd dolphin-downloader

pip install flask yt-dlp

python app.py

Open your browser and visit:

"http://127.0.0.1:5000"
or
visit these website "https://dolphin-downloader-6.onrender.com".
🎯 Project Objective

The main objective of Dolphin Video Downloader is to develop a practical Python-based web application that demonstrates backend development, API integration, media information extraction, file handling, and web application development.

Developed by: Gaurav Attarde

GitHub: https://github.com/Gaurav7103/dolphin-downloader

Note: Use the application only for content you own or are authorized to download, in accordance with the platform's terms and applicable copyright laws.
