# IndexMyLink API Wrapper & Integration Guide

A lightweight technical guide and code wrapper for integrating [IndexMyLink](https://indexmylink.com/#how) with Google Indexing API and IndexNow protocol for bulk URL indexing.

## 🚀 Features

- Bulk URL submission to IndexMyLink
- Google Indexing API integration scripts
- IndexNow protocol support (Bing, Yandex, Naver)
- Real-time indexing status tracking examples

## 📦 Installation & Setup

### Python Example
```python
import requests

api_key = "YOUR_INDEXMYLINK_API_KEY"
headers = {"Authorization": f"Bearer {api_key}"}

urls = ["https://example.com/page1", "https://example.com/page2"]
payload = {"urls": urls}

response = requests.post("https://api.indexmylink.com/v1/submit", json=payload, headers=headers)
print(response.json())

## Node.js Example

const axios = require('axios');

const apiKey = 'YOUR_INDEXMYLINK_API_KEY';
const urls = ['https://example.com/page1', 'https://example.com/page2'];

axios.post('https://api.indexmylink.com/v1/submit', { urls }, {
    headers: { Authorization: `Bearer ${apiKey}` }
})
.then(res => console.log(res.data))
.catch(err => console.error(err));

🔗 Google Indexing API Integration

To use this with Google's official Indexing API, you need a Service Account from Google Cloud Console.
Enable Indexing API in Google Cloud.
Download your service-account.json.
Use the script below to notify Google after submitting to IndexMyLink.
python

from google.oauth2 import service_account
from googleapiclient.discovery import build

SCOPES = ["https://www.googleapis.com/auth/indexing"]
SERVICE_ACCOUNT_FILE = "service-account.json"

credentials = service_account.Credentials.from_service_account_file(
    SERVICE_ACCOUNT_FILE, scopes=SCOPES)
service = build('indexing', 'v3', credentials=credentials)

def notify_google(url):
    endpoint = service.urlNotifications()
    body = {"url": url, "type": "URL_UPDATED"}
    response = endpoint.publish(body=body).execute()
    return response

⚡ IndexNow Protocol Support

# Example IndexNow Ping
import requests

domain = "example.com"
api_key = "YOUR_INDEXMYLINK_API_KEY"
urls = ["https://example.com/new-post"]

# IndexMyLink handles the key verification and pinging
requests.post(
    "https://api.indexmylink.com/v1/indexnow",
    json={"domain": domain, "urls": urls},
    headers={"Authorization": f"Bearer {api_key}"}
)

📖 Documentation & Resources

For complete API documentation, rate limits, and advanced usage guides, please visit:
👉 IndexMyLink Official Docs
🛠 Troubleshooting
401 Error: Check if your API key is correct.
429 Error: You have exceeded the rate limit. Wait before retrying.
Validation Error: Ensure all URLs start with http:// or https://.

📄 License


---

### **OPTION 2: For a GitHub Gist**

*Copy everything inside the box below:*

```markdown
# Complete Guide: Integrating IndexMyLink with Google Indexing API & IndexNow

This guide provides technical steps for developers to automate URL indexing using [IndexMyLink](https://indexmylink.com/#how).

## Prerequisites
1. An active IndexMyLink account.
2. API Key from your dashboard.
3. (Optional) Google Cloud Service Account for direct Google Indexing API access.

## Method 1: Basic API Submission
Use this method for quick bulk submissions to IndexMyLink's engine.

```python
import requests

api_key = "YOUR_API_KEY"
urls = ["https://yoursite.com/page1", "https://yoursite.com/page2"]

response = requests.post(
    "https://api.indexmylink.com/v1/submit",
    json={"urls": urls},
    headers={"Authorization": f"Bearer {api_key}"}
)
print(response.json())


Method 2: Google Indexing API Wrapper

from google.oauth2 import service_account
from googleapiclient.discovery import build

def notify_google(url, service_account_file="creds.json"):
    scopes = ["https://www.googleapis.com/auth/indexing"]
    credentials = service_account.Credentials.from_service_account_file(
        service_account_file, scopes=scopes)
    service = build('indexing', 'v3', credentials=credentials)
    
    endpoint = service.urlNotifications()
    body = {"url": url, "type": "URL_UPDATED"}
    return endpoint.publish(body=body).execute()


Method 3: IndexNow Protocol (Bing/Yandex/Naver)

IndexMyLink simplifies the IndexNow key verification process.
Generate your key in the IndexMyLink dashboard.
Place the key file at https://yourdomain.com/indexnow-key.txt.

curl -X POST https://api.indexmylink.com/v1/indexnow \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"domain": "yoursite.com", "urls": ["https://yoursite.com/new"]}'
Use the API to ping search engines:
