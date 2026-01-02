# Deployment Guide for Render

## Prerequisites Before Deploying

✅ **All done! These files have been created:**
- `Procfile` - Instructions for Render on how to run the app
- `runtime.txt` - Python version specification
- `render.yaml` - Render configuration file
- Updated `requirements.txt` - Added gunicorn and whitenoise
- Updated `settings.py` - Production-ready configuration
- `.gitignore` - Already configured

## Step-by-Step Deployment to Render

### Step 1: Prepare Your Code
```bash
# Make sure everything is working locally first
python manage.py migrate
python manage.py runserver
```

### Step 2: Create GitHub Repository
```bash
# Initialize git (if not already done)
git init
git add .
git commit -m "Prepare for Render deployment"

# Create a repository on GitHub and push
git remote add origin https://github.com/yourusername/voice_recognation.git
git branch -M main
git push -u origin main
```

**IMPORTANT:** Make sure `bangla_speech_models.pkl` is included in your repo. If it's too large:
- Add to `.gitignore`
- Upload to Google Drive or AWS S3
- Update `model_loader.py` to download it at runtime

### Step 3: Deploy on Render

1. Go to [render.com](https://render.com)
2. Sign up with GitHub account
3. Click "New +" → "Web Service"
4. Select your GitHub repository
5. Fill in deployment settings:
   - **Name:** `bangla-voice-app` (or your choice)
   - **Environment:** Python 3
   - **Build Command:** 
     ```
     pip install -r requirements.txt && python manage.py migrate && python manage.py collectstatic --noinput
     ```
   - **Start Command:**
     ```
     gunicorn bangla_voice.wsgi:application
     ```
6. Click "Advanced" and add Environment Variables:
   - `DEBUG` = `False`
   - `SECRET_KEY` = Generate a secure key (or let Render generate it)
   - `ALLOWED_HOSTS` = `your-app-name.onrender.com`

### Step 4: Deploy
- Click "Create Web Service"
- Render will build and deploy automatically
- Your app will be live at `your-app-name.onrender.com`

## Important Notes

### Model File (`bangla_speech_models.pkl`)
The model file is required for predictions to work. Options:

**Option A: Include in repo** (if < 100MB)
- Just commit and push normally
- Should work automatically

**Option B: Host separately** (if large)
1. Upload to Google Drive
2. In `voice_recognition/model_loader.py`, add:
   ```python
   import gdown
   
   MODEL_PATH = "bangla_speech_models.pkl"
   if not os.path.exists(MODEL_PATH):
       gdown.download("https://drive.google.com/uc?id=YOUR_FILE_ID", MODEL_PATH, quiet=False)
   ```
3. Add `gdown>=4.0.0` to `requirements.txt`

### Static Files
- Handled automatically by WhiteNoise
- Your CSS/JS will be served correctly

### Database
- Using SQLite (fine for small projects)
- Data persists on Render's free tier
- For production, upgrade to PostgreSQL

## Troubleshooting

**App crashes on deploy?**
- Check logs: Render dashboard → Logs tab
- Common issues: Missing model file, wrong SECRET_KEY, syntax errors

**Predictions not working?**
- Verify model file path
- Check `voice_recognition/model_loader.py`
- Ensure librosa/soundfile are properly installed

**Slow first request?**
- Free tier spins down after inactivity - normal behavior
- Upgrade to paid tier for no-sleep

## Next Steps
- Monitor performance on Render dashboard
- If successful, consider upgrading to paid tier for better performance
- Add SSL certificate (automatic on Render)
- Set up custom domain (optional)

**Your app is now production-ready! 🚀**
