# Email Spam Detector

Flask + scikit-learn backend, React (Vite) frontend, optional Gmail inbox scan (read-only).

## 1. Run the backend (terminal 1)
    cd backend
    python -m venv venv
    source venv/bin/activate        # Windows: venv\Scripts\activate
    pip install -r requirements.txt
    python generate_data.py         # creates data/messages.csv
    python train.py                 # trains + prints Accuracy/Precision/Recall/F1
    python app.py                   # API on http://127.0.0.1:5000

## 2. Run the frontend (terminal 2)
    cd frontend
    npm install
    npm run dev                     # open http://localhost:5173  (use "localhost", not 127.0.0.1)

## 3. Gmail setup (one time, only needed for the "Gmail inbox" tab)
1. Go to https://console.cloud.google.com and create a project.
2. APIs & Services > Library > enable **Gmail API**.
3. Configure the OAuth consent screen (Google Auth Platform): user type **External**,
   add the scope `.../auth/gmail.readonly`, and add your own Gmail address as a **Test user**.
4. Credentials > Create credentials > **OAuth client ID** > type **Web application**.
   Under "Authorized redirect URIs" add exactly:
       http://localhost:5173/api/gmail/callback
5. Download the JSON file and save it as `backend/credentials.json`.
6. Restart the backend, open http://localhost:5173, go to **Gmail inbox** > **Connect Gmail**.
   Google will show an "app not verified" warning (it is your own app in test mode):
   Advanced > Go to app > Allow.

Notes
- Access is read-only (`gmail.readonly`). Emails are classified locally by your own model and are not sent anywhere.
- Your login token is saved in `backend/token.json`. Disconnect in the UI deletes it. Never share or commit
  `credentials.json` / `token.json`.
- In Google's "Testing" mode the token expires after about 7 days; just reconnect.
