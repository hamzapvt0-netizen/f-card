HAMZA SHOPPING STORE - READY TO DEPLOY

FILES
- app.py: Flask shopping website and admin dashboard
- requirements.txt: Python dependencies
- Procfile: production start command

LOCAL TEST (Mac / Windows)
1. Install Python 3.10 or newer.
2. Open Terminal in this folder.
3. Run: python -m venv .venv
4. Activate it (Mac/Linux): source .venv/bin/activate
   Windows: .venv\Scripts\activate
5. Run: pip install -r requirements.txt
6. Set environment variables before public deployment (see below).
7. Run: python app.py
8. Open http://127.0.0.1:5000

RENDER DEPLOYMENT
1. Upload app.py, requirements.txt and Procfile to a GitHub repository.
2. In Render choose New + -> Web Service and connect that repository.
3. Build Command: pip install -r requirements.txt
4. Start Command: gunicorn app:app
5. Add environment variables:
   SECRET_KEY = a long random secret value
   ADMIN_EMAIL = your chosen admin email
   ADMIN_PASSWORD = a strong unique password
   DB_PATH = /var/data/hamza_shopping_store.db  (when using a mounted disk)
6. Add a Render persistent disk mounted at /var/data to keep SQLite data across deploys/restarts.

IMPORTANT
- Change the default demo admin credentials by setting ADMIN_EMAIL and ADMIN_PASSWORD before the first start.
- Default demo login if you do not configure them: admin@hamza.com / Admin@123. Do not leave these defaults on a public website.
- SQLite data is not durable on a typical ephemeral hosting filesystem. Use a persistent disk and set DB_PATH as above.
- This app currently offers Cash on Delivery; no online payment gateway is connected.
