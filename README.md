# Face Aging & De-Aging (Flask + OpenCV)

Web app that ages or de-ages a face in a photo. Tries a hosted GAN
(via `gradio_client` -> Hugging Face Space `Robys01/Face-Aging`) first,
falls back to a local OpenCV/PIL heuristic pipeline (wrinkles, skin tone
shift, sagging/lifting, age spots) if the GAN call fails or is unavailable.

## Local run
```bash
pip install -r requirements.txt
python app.py
```
App runs at http://localhost:7860

## API
- `POST /api/process` — body: `{ image_b64, direction: "age"|"deage", target_age: 10-80 }`
- `POST /api/upload`   — multipart file upload, returns base64 preview
- `GET  /api/health`   — status check

## Deploy (Hugging Face Spaces, free)
1. Create a new Space -> SDK: **Docker** -> template: Blank
2. Push this repo to the Space's git remote:
   ```bash
   git remote add space https://huggingface.co/spaces/<user>/<space-name>
   git push space main
   ```
3. Space builds from the included `Dockerfile` and serves on port 7860.
