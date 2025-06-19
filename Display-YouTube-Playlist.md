# 🔴 Display Jarvis YouTube Playlist!

To display the Jarvis YouTube Playlist to build an multi-page & multi-functional streamlit interface.

You need to have an YouTube API key to fetch all list of the videos & render them on streamlit interface.

## Get your YouTube API key

1. Go to Google cloud console and create a project over there.
[![image](https://github.com/user-attachments/assets/2e1a37af-f6a5-4d96-8a42-c567c7748ae8)](https://console.cloud.google.com/apis/dashboard)

2. Click on Credentials to create your own youtube API key.

3. Now click on ***+ Create credentials*** dropdown list.
![image](https://github.com/user-attachments/assets/a2abcb87-1f4a-4364-b05f-bf4d0a37738d)

4. Select API key which helps you to fetch all list of videos in the youtube playlist.
![image](https://github.com/user-attachments/assets/f3b7682a-0f0a-42d9-ac70-47a0c38eb8e6)

5. Copy the API key and store it as a confidential credentials in `.streamlit/secrets.toml` file.
```toml
YOUTUBE_API_KEY="xxx"
```

NOTE: Later you can also able to see your api key using `Show key` option.
![image](https://github.com/user-attachments/assets/7d860bdf-9494-4af8-9884-f4f8f3a1af46)
