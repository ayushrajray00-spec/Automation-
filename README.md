
🚀 StudioFlow – YouTube & Instagram Automation

An automated content publishing project designed to simplify video preparation, scheduling, and publishing across YouTube Shorts and Instagram Reels.

🎯 Main Objectives

- Automate YouTube Shorts publishing.
- Automate Instagram Reels publishing.
- Prepare SEO-friendly video titles and descriptions.
- Generate relevant hashtags and tags.
- Schedule videos automatically.
- Track publishing status.
- Reduce manual work through GitHub Actions.

✨ Features

1. Video upload and management.
2. Automated YouTube publishing.
3. Instagram Reels publishing integration.
4. SEO metadata preparation.
5. Scheduled content publishing.
6. Upload status tracking.
7. Secure API credential management.
8. GitHub Actions workflow automation.

🛠️ Technologies

- Python 3.11+
- HTML, CSS and JavaScript
- YouTube Data API v3
- Instagram Graph API
- GitHub Actions
- GitHub Pages

📂 Project Structure

Automation-/
│
├── index.html
├── README.md
├── bot.py
├── requirements.txt
├── .gitignore
│
├── metadata/
│   └── queue.json
│
├── videos/
│   └── upload-video-here.txt
│
└── .github/
    └── workflows/
        └── publish.yml

⚙️ Installation

1. Clone or download this repository.
2. Install Python 3.11 or newer.
3. Install dependencies:

pip install -r requirements.txt

4. Add your MP4 video to the videos folder.
5. Update metadata/queue.json with your video title, description, hashtags and publishing time.

🔐 API Configuration

Configure the following GitHub Actions repository secrets:

- YT_CLIENT_ID
- YT_CLIENT_SECRET
- YT_REFRESH_TOKEN

Never publish API keys, OAuth tokens or passwords in public repository files.

Instagram publishing requires separate Meta API credentials and an eligible Instagram professional account.

⏰ Automation Workflow

GitHub Actions checks the publishing queue every 15 minutes.

When a scheduled video is due, the workflow:

1. Checks the video queue.
2. Finds a pending video.
3. Validates the video file.
4. Connects to the authorized YouTube account.
5. Uploads the video.
6. Saves the video ID and publishing status.

📊 Publishing Status

Each video can have the following status:

- Pending
- Uploaded
- Failed
- Disabled

🌐 Live Dashboard

GitHub Pages:

https://ayushrajray00-spec.github.io/Automation-/

🔒 Security

- Store credentials only in GitHub Secrets.
- Never expose refresh tokens.
- Review publishing permissions.
- Test uploads using unlisted visibility first.
- Use only content you have permission to publish.

⚠️ Important Limitations

This project provides scheduled publishing infrastructure. AI video generation, automatic thumbnail generation, AI-based trend research and Instagram publishing require additional integrations and implementation.

Automation does not guarantee viral views or engagement.

📌 Future Improvements

- AI video generation.
- Automatic thumbnail creation.
- Trend and keyword research.
- AI-assisted title and hashtag generation.
- Instagram Reels API integration.
- Analytics dashboard.
- Multi-channel publishing.

👨‍💻 Project

StudioFlow – Content Creation & Publishing Automation

Built with GitHub, Python and AI-assisted workflows.
