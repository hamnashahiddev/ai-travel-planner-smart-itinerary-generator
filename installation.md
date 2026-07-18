# 🚀 Installation Guide

Welcome to the **AI Travel Planner & Smart Itinerary Generator** installation guide.

This document walks you through setting up the project from scratch so you can successfully run the workflow in your own n8n environment.

---

# 📋 Table of Contents

- Prerequisites
- Project Requirements
- Clone the Repository
- Install n8n
- Import the Workflows
- Configure Google Services
- Configure AI Credentials
- Configure Weather API
- Configure Gmail
- Test the Workflow
- Troubleshooting

---

# 🛠 Prerequisites

Before getting started, ensure you have the following:

- Git
- n8n (Cloud or Self-hosted)
- Google Account
- Groq API Key
- Internet Connection

Basic knowledge of:

- n8n Workflows
- API Integrations
- Google Workspace

---

# 📦 Project Requirements

| Requirement | Version |
|-------------|---------|
| n8n | Latest Stable Version |
| Groq API | Active API Key |
| Google Forms | Required |
| Google Sheets | Required |
| Gmail | Required |
| Open-Meteo API | No API Key Required |
| OpenStreetMap (Overpass API) | Public API |

---

# 📥 Clone the Repository

Clone the repository using Git.

```bash
git clone https://github.com/your-username/ai-travel-planner-smart-itinerary-generator.git
```

Move into the project directory.

```bash
cd ai-travel-planner-smart-itinerary-generator
```

---

# ⚙ Install n8n

If you don't already have n8n installed, follow the official installation guide:

https://docs.n8n.io/

You can use either:

- n8n Cloud
- Self-hosted n8n
- Docker
- npm

---

# 📂 Import the Workflows

Inside n8n:

1. Create a new workflow.
2. Click **Import from File**.
3. Import:

```
workflows/ai-travel-planner.json
```

Repeat for:

```
workflows/weather-service.json
```

Both workflows should now appear in your workspace.

---

# 🔑 Configure Credentials

Before running the workflow, configure the required credentials.

---

## Google Forms

Create your Google Form with fields such as:

- Full Name
- Email
- Destination
- Departure Date
- Return Date
- Budget
- Adults
- Children
- Travel Style
- Hotel Preference
- Transportation
- Interests
- Food Preference
- Additional Notes

Connect the form to a Google Sheet.

---

## Google Sheets

Create credentials inside n8n.

Grant access to your spreadsheet.

Update the Google Sheets nodes with:

- Spreadsheet ID
- Worksheet Name

---

## Gmail

Create Gmail OAuth credentials.

Connect Gmail inside n8n.

Update the Gmail node to use your configured credential.

---

## Groq AI

Generate an API Key from the Groq Console.

Inside n8n:

- Open the AI Model credentials
- Add your Groq API Key
- Save the credential

---

# 🌤 Configure Weather Service

The project uses:

- Open-Meteo Geocoding API
- Open-Meteo Forecast API

No API key is required.

Verify that the HTTP Request nodes point to:

Geocoding

```
https://geocoding-api.open-meteo.com/v1/search
```

Forecast

```
https://api.open-meteo.com/v1/forecast
```

---

# 🗺 Configure OpenStreetMap

The project retrieves location-based recommendations using the OpenStreetMap Overpass API.

Default endpoint:

```
https://overpass-api.de/api/interpreter
```

If the public server is temporarily unavailable due to heavy traffic, you may switch to another Overpass instance.

---

# ▶ Run the Workflow

After completing the configuration:

1. Activate the workflow.
2. Submit the Google Form.
3. Wait for the workflow to execute.
4. Verify the execution in n8n.

---

# ✅ Expected Workflow

```
Google Form
      │
      ▼
Validate Request
      │
      ▼
Generate Request ID
      │
      ▼
Prepare Travel Data
      │
      ▼
Google Sheets
      │
      ▼
AI Agent
      │
      ▼
Weather Service
      │
      ▼
Generate Itinerary
      │
      ▼
Send Gmail
```

---

# 📧 Expected Output

After successful execution:

✔ Request logged in Google Sheets

✔ Personalized travel itinerary generated

✔ Weather information included

✔ Hotel recommendations generated

✔ Restaurant recommendations generated

✔ Tourist attractions suggested

✔ Travel tips included

✔ Email delivered to the traveler

---

# 🧪 Testing

Recommended test data:

| Field | Example |
|--------|----------|
| Destination | Paris |
| Budget | 5000 |
| Adults | 2 |
| Travel Style | Luxury |
| Hotel | 5-Star |
| Transportation | Rental Car |
| Food Preference | Halal |

This provides a rich AI-generated itinerary for testing.

---

# 🔍 Troubleshooting

## Workflow does not start

Check:

- Google Form connection
- Trigger configuration
- Workflow activation

---

## Google Sheets is not updating

Verify:

- OAuth credentials
- Spreadsheet ID
- Worksheet permissions

---

## AI Agent returns empty output

Verify:

- Groq API Key
- Prompt configuration
- Structured output mapping

---

## Weather data is missing

Check:

- Destination spelling
- Geocoding response
- HTTP Request nodes

---

## Gmail email not received

Verify:

- Gmail credentials
- Recipient email
- Spam folder

---

# 🔒 Security

Never commit:

- API Keys
- OAuth Credentials
- Service Account JSON
- `.env` files
- Personal information

The repository includes a `.gitignore` file to help prevent accidental exposure of sensitive data.

---

# 📚 Additional Documentation

For more information, refer to:

- `README.md`
- `architecture.md`
- `FAQ.md`
- `troubleshooting.md`
- `CONTRIBUTING.md`
- `CHANGELOG.md`

---

# 🎉 You're Ready!

Congratulations! 🎉

Your **AI Travel Planner & Smart Itinerary Generator** should now be fully configured and ready to automate personalized travel planning using AI, workflow automation, and live weather data.

If you encounter any issues, please open an issue in the GitHub repository or refer to the troubleshooting guide.