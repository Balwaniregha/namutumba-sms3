NAMUTUMBA SMS RENDER RESCUE VERSION

This version embeds the HTML templates inside app.py, so it can run even if the templates folder is not uploaded.

Upload only these files to GitHub:
- app.py
- requirements.txt
- Procfile
- runtime.txt
- render.yaml

Render settings:
Language: Python 3
Build Command: pip install -r requirements.txt
Start Command: gunicorn app:app
Root Directory: leave blank
Environment variables: only SECRET_KEY is needed for first testing. Delete DATABASE_URL for now.

Login:
admin / admin123
teacher / teacher123
