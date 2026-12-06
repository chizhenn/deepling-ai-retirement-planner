# DeepLing: AI Retirement Planner

A Streamlit web app that gives personalised retirement planning advice. Users upload their spending data, ask a question by text or voice, and a Qwen LLM analyses their habits and returns a retirement plan with follow-up questions.

Alibaba Cloud AI Hackathon team project ([original repo](https://github.com/yeexiong17/DeepLing_AlibabaCloudAIHackathon)). 🏆 Top 13 Finalist.

**Tech stack:** Python, Streamlit, Qwen-plus (Alibaba Cloud DashScope), Alibaba Cloud Speech Recognition, pandas, pydub

## Features
- **Spending analysis:** upload CSV, Excel or TXT spending records; savings documents can be added for context.
- **Voice or text input:** record live, upload an audio file (.wav, .pcm, .mp3), or type the question.
- **AI plan:** Qwen-plus generates a personalised recommendation and insights.
- **Follow-up:** suggests follow-up questions to guide the user through planning.

## Files
| File | Purpose |
|---|---|
| `retire_smart_app.py` | Streamlit app: uploads, LLM calls and UI |
| `custom_speech_recognition.py` | Alibaba Cloud short-sentence speech recognition |
| `requirements.txt` | Python dependencies |

## Run
Requires [FFmpeg](https://ffmpeg.org/) for audio conversion.
```bash
pip install -r requirements.txt
export DASHSCOPE_API_KEY=your-key
export ASR_APP_KEY=your-app-key
export ASR_TOKEN=your-token
streamlit run retire_smart_app.py
```
