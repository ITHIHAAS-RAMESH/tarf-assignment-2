# tarf-assignment-2

This n8n workflow connects Twilio WhatsApp, Google Drive, and Google Gemini to let you list, summarize, delete, and move files in your Google Drive, all from WhatsApp.

Features
LIST – Send LIST /<folderName> to get a list of files in a Google Drive folder.

SUMMARY – Send SUMMARY /<folderName> to receive AI-generated summaries of files using Google Gemini.

DELETE – Send DELETE /<folderName>/<fileName> to delete a file from Google Drive.

MOVE – Send MOVE /<folderName>/<fileName> /<targetFolderName> to move a file to another folder.

## 1. Twilio WhatsApp Sandbox Setup

1. Log in to [Twilio Console] (https://www.twilio.com/console).
2. Go to **Messaging → Try it out → Send a WhatsApp message**.
3. Activate the **Sandbox** and follow the instructions:
   - Send the provided **join code** message to `+14155238886` on WhatsApp from your phone.
4. In the **Sandbox configuration**:
   - Set the **WHEN A MESSAGE COMES IN** webhook to your n8n webhook URL:  
     ```
     https://<your-n8n-instance>/webhook/twilio
     ```
5. Note down:
   - **Account SID**
   - **Auth Token**
   - **Sandbox WhatsApp Number** (e.g., `whatsapp:+14155238886`)

---

## 2. Google Drive API & Credentials Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a **new project** or select an existing one.
3. Enable **Google Drive API** from the API library.
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**.
5. Choose **Web application** and set the redirect URI to your n8n instance:  https://<your-n8n-instance>/rest/oauth2-credential/callback
6. Download the `client_secret.json` file.
7. In n8n, create a new **Google Drive OAuth2** credential using these details.
8. Grant access to your Google Drive when prompted.

---

video link : https://youtu.be/RgxHYZwkqQM

    


