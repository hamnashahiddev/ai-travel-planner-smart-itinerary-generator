<div align="center">

<img src="https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png" width="120" alt="n8n Logo"/>
</div>

<!-- 
========================================================= -->

---
<h1 align="center">🌍 AI Travel Planner & Smart Itinerary Generator</h1>

<p align="center">
  <img src="hamnashahiddev-banner.png" alt="AI Travel Planner Banner" width="100%">
</p>

---
<h2 align="center"> AI Travel Planner & Smart Itinerary Generator</h2>

<p align="center">
An AI-powered travel planning workflow built with <strong>n8n</strong> that automatically creates personalized travel itineraries using AI, live weather data, hotel recommendations, restaurant suggestions, tourist attractions, and email automation.
</p>

<p align="left">

![License](https://img.shields.io/github/license/hamnashahiddev/AI-Travel-Planner-Smart-Itinerary-Generator?style=for-the-badge)![n8n](https://img.shields.io/badge/n8n-AI%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)![Groq](https://img.shields.io/badge/Groq-LLM-black?style=for-the-badge)![Open-Meteo](https://img.shields.io/badge/Open--Meteo-Weather%20API-0099ff?style=for-the-badge)![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Overpass%20API-7EBC6F?style=for-the-badge)
![Google Forms](https://img.shields.io/badge/Google-Forms-7248B9?style=for-the-badge&logo=googleforms)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853?style=for-the-badge&logo=googlesheets)
![Gmail](https://img.shields.io/badge/Gmail-Automation-EA4335?style=for-the-badge&logo=gmail)

</p>



---
<details open>
<summary><h2>📑 Table of Contents</h2></summary>

- [✨ Overview](#-overview)
- [🚀 Features](#-features)
- [🧠 AI Capabilities](#-ai-capabilities)
- [🛠 Tech Stack](#-tech-stack)
- [📂 Repository Structure](#-repository-structure)
- [🌟 Highlights](#-highlights)
- [🏗️ System Architecture](#️-system-architecture)
- [🔄 Main Workflow](#-main-workflow)
- [⚙️ Main Workflow Nodes](#️-main-workflow-nodes)
- [🤖 AI Agent](#-ai-agent)
- [🛠️ AI Tools](#️-ai-tools)
- [🌦️ Weather Service Workflow](#️-weather-service-workflow)
- [🌍 Weather Service Flow](#-weather-service-flow)
- [☁️ Weather Workflow Nodes](#️-weather-workflow-nodes)
- [🔍 APIs Used](#-apis-used)
- [📸 Application Screenshots](#-application-screenshots)
- [🚀 Installation](#-installation)
- [📥 Clone Repository](#-clone-repository)
- [⚙️ Import the Workflows](#️-import-the-workflows)
- [🔑 Configure Credentials](#-configure-credentials)
- [▶️ Running the Project](#️-running-the-project)
- [📝 Example Travel Request](#-example-travel-request)
- [📤 Sample AI Output](#-sample-ai-output)
- [📚 Project Documentation](#-project-documentation)
- [📂 Prompts](#-prompts)
- [⚠️ Error Handling](#️-error-handling)
- [🔮 Future Improvements](#-future-improvements)
- [💡 Learning Outcomes](#-learning-outcomes)
- [🤝 Contributing](#-contributing)
- [⭐ Support](#-support)
- [👩‍💻 Author](#-author)
- [📜 License](#-license)
- [🙏 Acknowledgements](#-acknowledgements)

</details>

---
# ✨ Overview

Planning a trip usually requires switching between multiple websites to check the weather, search for hotels, discover tourist attractions, find restaurants, and organize everything into a single itinerary.

This project automates the entire process.

The workflow collects traveler information through **Google Forms**, validates the request, stores it in **Google Sheets**, invokes an **AI Agent** powered by **Groq LLM**, retrieves **live weather data**, searches for **hotels**, **restaurants**, and **tourist attractions**, and generates a fully personalized itinerary that is automatically delivered via **Gmail**.

The solution demonstrates how AI agents can orchestrate multiple tools and APIs inside an intelligent automation workflow built with **n8n**.

---

# 🚀 Features

- 🤖 AI-powered itinerary generation
- 🌤️ Live weather forecasting
- 🏨 Hotel recommendations
- 🍽️ Restaurant recommendations
- 🏛️ Tourist attraction suggestions
- 📋 Google Forms integration
- 📊 Google Sheets request logging
- 📧 Automatic itinerary delivery via Gmail
- 🧠 AI Agent with tool calling
- 🌍 Destination validation
- 📍 Geocoding using Open-Meteo
- 🧳 Personalized travel planning
- 💰 Budget-aware recommendations
- 🚗 Transportation-aware planning
- 🎯 Interest-based itinerary creation
- 🍜 Food preference consideration
- 🏖️ Travel style customization
- 🏗️ Modular Weather Service workflow
- 📦 Structured AI outputs
- ⚠️ Error handling and request validation

---

# 🧠 AI Capabilities

The AI Agent intelligently analyzes:

- Destination
- Budget
- Travel Dates
- Number of Travelers
- Hotel Preference
- Transportation
- Travel Style
- Food Preference
- Personal Interests
- Additional Notes

Using this information, it dynamically calls multiple tools to produce a personalized travel plan.

---

# 🛠 Tech Stack

| Category | Technology |
|-----------|------------|
| Automation Platform | n8n |
| AI Model | Groq LLM |
| Workflow Engine | n8n AI Agent |
| Weather API | Open-Meteo |
| Geocoding API | Open-Meteo Geocoding |
| Places Search | OpenStreetMap Overpass API |
| Forms | Google Forms |
| Database | Google Sheets |
| Email Service | Gmail |
| Output Parser | Structured Output Parser |

---

# 📂 Repository Structure

```text
AI-Travel-Planner-Smart-Itinerary-Generator
│
├── docs/
│   ├── gmail-output-1.png
│   ├── gmail-output-2.png
│   ├── gmail-output-3.png
│   ├── google-sheets-database.png
│   ├── travel-request-form1.png
│   ├── travel-request-form2.png
│   └── travel-request-form3.png
│
├── prompts/
│   ├── system-prompt.txt
│   └── user-prompt.txt
│
├── AI Travel Planner & Smart Itinerary Generator (1).json
├── Weather Service.json
├── architecture.md
├── architecture.png
├── installation.md
├── node-explanation.md
├── troubleshooting.md
├── sample-output.json
├── README.md
└── LICENSE
```

---

# 🌟 Highlights

✅ End-to-end AI automation

✅ Modular workflow architecture

✅ Reusable Weather Service

✅ Intelligent tool calling

✅ Structured AI outputs

✅ Real-world API integrations

✅ Error handling

✅ Google Workspace integration

✅ Personalized recommendations

✅ Production-ready workflow design

# 🏗️ System Architecture

This project follows a modular AI automation architecture where each component is responsible for a specific task.

The **Main Workflow** handles travel requests, validation, AI reasoning, and itinerary generation, while the **Weather Service Workflow** acts as an independent reusable microservice responsible for weather forecasting.

This separation improves scalability, maintainability, and reusability.

<p align="center">
<img src="architecture.png" width="100%">
</p>

---

# 🔄 Main Workflow

The primary workflow orchestrates the complete travel planning process from user input to itinerary delivery.

<p align="center">
<img src="main-workflow.png" width="100%">
</p>

## Workflow Pipeline

```mermaid
flowchart LR

A[Google Form] --> B[Travel Request Intake]
B --> C[Prepare Travel Data]
C --> D[Generate Request ID]
D --> E[Validate Request]
E --> F[Request Logging]
F --> G[AI Agent]

G --> H[Weather Service]
G --> I[Hotel Search]
G --> J[Restaurant Search]
G --> K[Tourist Attractions]

H --> L[Personalized Itinerary]
I --> L
J --> L
K --> L

L --> M[Gmail Delivery]
```

---
| Step | Node | Purpose |
|------|------|---------|
| 1 | Travel Request Intake | Receives traveler information from Google Forms |
| 2 | Prepare Travel Data | Formats and standardizes input data |
| 3 | Generate Request ID | Creates a unique request identifier |
| 4 | Validate Travel Request | Ensures required fields are present |
| 5 | If | Routes valid and invalid requests |
| 6 | Request Logging | Stores requests inside Google Sheets |
| 7 | AI Agent | Generates personalized itinerary |
| 8 | Weather Service | Retrieves live weather forecast |
| 9 | Search Hotels | Finds nearby hotels |
|10 | Search Restaurants | Finds recommended restaurants |
|11 | Search Tourist Attractions | Finds nearby attractions |
|12 | Structured Output Parser | Converts AI output into structured data |
|13 | Edit Fields | Formats email-ready content |
|14 | Gmail | Sends itinerary to traveler |

---

# 🤖 AI Agent

The AI Agent acts as the brain of the entire automation.

It receives traveler information and intelligently decides which tools to call based on the user's request.

### The AI Agent can:

- Analyze traveler preferences
- Understand travel style
- Interpret budget
- Consider hotel preference
- Understand food preference
- Analyze transportation requirements
- Understand traveler interests
- Generate personalized recommendations
- Call external tools automatically
- Produce structured JSON outputs

---

# 🛠️ AI Tools

| Tool | Purpose |
|-------|----------|
| Weather Service | Retrieves live weather |
| Search Hotels | Finds accommodation |
| Search Restaurants | Finds nearby restaurants |
| Search Tourist Attractions | Discovers places to visit |
| Structured Output Parser | Formats AI response |

---

# 🌦️ Weather Service Workflow

Instead of embedding weather logic inside the main workflow, the weather functionality has been separated into its own reusable service.

This allows the weather workflow to be reused by any future automation project.

<p align="center">
<img src="weather-service-workflow.png" width="100%">
</p>

---


## Weather Service Workflow

```mermaid
flowchart LR

A[Receive Destination] --> B[Geocoding API]

B --> C[Coordinates Validation]

C --> D{Coordinates Found?}

D -->|Yes| E[Weather Forecast API]

D -->|No| F[Destination Not Found]

E --> G[Format Weather Response]

G --> H[Return Weather Data]
```

---

# ☁️ Weather Workflow Nodes

| Step | Node | Responsibility |
|------|------|----------------|
| 1 | Execute Workflow Trigger | Receives destination from main workflow |
| 2 | Get Coordinates | Converts destination into latitude & longitude |
| 3 | Coordinates Found | Validates destination |
| 4 | Get Weather Forecast | Retrieves live weather |
| 5 | Edit Fields | Returns structured weather response |
| 6 | Destination Not Found | Handles invalid locations |

---

# 🔍 APIs Used

## 🌤️ Open-Meteo Geocoding API

Converts destination names into geographic coordinates.

Example:

```
Paris → Latitude + Longitude
```

---

## 🌦️ Open-Meteo Forecast API

Provides:

- Maximum temperature
- Minimum temperature
- Timezone
- Country
- Weather overview

---

## 🗺️ OpenStreetMap Overpass API

Used for discovering nearby:

- Hotels
- Restaurants
- Tourist Attractions

based on destination coordinates.

---

# 📸 Application Screenshots

## 📝 Travel Request Form

<p align="center">
<img src="docs/travel-request-form1.png" width="90%">
</p>

<p align="center">
<img src="docs/travel-request-form2.png" width="90%">
</p>

<p align="center">
<img src="docs/travel-request-form3.png" width="90%">
</p>

---

## 📊 Google Sheets Database

<p align="center">
<img src="docs/google-sheets-database.png" width="95%">
</p>

---

## 📧 Email Output

### Email Preview 1

<p align="center">
<img src="docs/gmail-output-1.png" width="95%">
</p>

---

### Email Preview 2

<p align="center">
<img src="docs/gmail-output-2.png" width="95%">
</p>

---

### Email Preview 3

<p align="center">
<img src="docs/gmail-output-3.png" width="95%">
</p>

# 🚀 Installation

## Prerequisites

Before getting started, make sure you have the following:

- n8n (Latest Version)
- Google Account
- Groq API Key
- Internet Connection
- Open-Meteo API (No API Key Required)
- OpenStreetMap Overpass API
- Gmail Credentials
- Google Sheets Access

---

# 📥 Clone Repository

```bash
git clone https://github.com/hamnashahiddev/AI-Travel-Planner-Smart-Itinerary-Generator.git

cd AI-Travel-Planner-Smart-Itinerary-Generator
```

---

# ⚙️ Import the Workflows

Import both workflow files into n8n.

### Main Workflow

```
AI Travel Planner & Smart Itinerary Generator (1).json
```

### Weather Service

```
Weather Service.json
```

---

# 🔑 Configure Credentials

After importing the workflows, configure the required credentials in n8n.

| Service | Required |
|----------|----------|
| Gmail | ✅ |
| Google Sheets | ✅ |
| Google Forms Trigger | ✅ |
| Groq Chat Model | ✅ |

The following APIs do **not** require authentication:

- Open-Meteo Geocoding API
- Open-Meteo Forecast API
- OpenStreetMap Overpass API

---

# ▶️ Running the Project

1. Import both workflows into n8n.
2. Configure all credentials.
3. Activate the **Weather Service** workflow.
4. Activate the **Main Workflow**.
5. Open the Google Form.
6. Submit a travel request.
7. Watch the workflow execute automatically.
8. Receive the personalized itinerary via Gmail.

---

# 📝 Example Travel Request

| Field | Value |
|--------|-------|
| Name | John Doe |
| Destination | Paris |
| Budget | 5000 |
| Adults | 2 |
| Children | 1 |
| Travel Style | Luxury |
| Hotel Preference | 5-Star |
| Transportation | Rental Car |
| Interests | Museums, Beaches, Food |
| Food Preference | Halal |

---

# 📤 Sample AI Output

A sample structured response generated by the AI Agent is available in:

```
sample-output.json
```

Example output includes:

- Trip Summary
- Weather Overview
- Day-by-Day Itinerary
- Hotel Recommendations
- Restaurant Recommendations
- Tourist Attractions
- Transportation Advice
- Packing Tips
- Travel Tips

---

# 📚 Project Documentation

This repository includes detailed documentation for every part of the project.

| File | Description |
|------|-------------|
| README.md | Project Overview |
| architecture.md | System Design |
| installation.md | Installation Guide |
| node-explanation.md | Node-by-Node Explanation |
| troubleshooting.md | Common Issues & Solutions |
| FAQ.md | Frequently Asked Questions |
| CONTRIBUTING.md | Contribution Guidelines |
| CHANGELOG.md | Version History |
| CODE_OF_CONDUCT.md | Community Guidelines |
| sample-output.json | Example AI Response |

---

# 📂 Prompts

The AI Agent uses two prompt files.

```
prompts/
├── system-prompt.txt
└── user-prompt.txt
```

These prompts define the AI's behavior and itinerary generation logic.

---

# ⚠️ Error Handling

The workflow includes multiple validation and recovery mechanisms:

- Missing destination detection
- Invalid request validation
- Destination verification
- Invalid coordinate handling
- Structured AI output validation
- Modular weather service fallback
- Request logging before AI execution

---

# 🔮 Future Improvements

Planned enhancements include:

- ✈️ Flight price integration
- 🏨 Booking.com integration
- 🌍 Google Maps integration
- 💳 Currency conversion
- 💬 WhatsApp itinerary delivery
- 📱 Telegram notifications
- 🧠 Memory-enabled AI Agent
- 🌐 Multi-language support
- 📍 Interactive Maps
- 🎫 Event recommendations
- 🚆 Public transport suggestions
- 📅 Calendar integration

---

# 💡 Learning Outcomes

This project demonstrates practical experience with:

- AI Agents
- Workflow Automation
- API Integration
- Prompt Engineering
- Structured AI Outputs
- Modular Workflow Design
- Google Workspace Automation
- Error Handling
- Real-world AI Applications

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

Please read **CONTRIBUTING.md** before submitting changes.

---

# ⭐ Support

If you found this project useful:

⭐ Star this repository

🍴 Fork the project

🛠️ Suggest improvements

🐞 Report issues

Sharing the project helps others discover it and motivates future development.

---

# 👩‍💻 Author

## Hamna Shahid

**AI Automation Engineer**

Passionate about building AI-powered automation workflows using **n8n**, **LLMs**, **APIs**, and **No-Code Automation**.

### Connect with me

- 💼 LinkedIn: https://linkedin.com/in/hamna-shahid-a3738a339
- 💻 GitHub: https://github.com/hamnashahiddev

---

# 📜 License

This project is licensed under the MIT License.

See the **LICENSE** file for more information.

---

# 🙏 Acknowledgements

Special thanks to the open-source tools and platforms that made this project possible.

- n8n
- Groq
- Open-Meteo
- OpenStreetMap
- Google Forms
- Google Sheets
- Gmail

---

<div align="center">

## 🌍 Built with AI, Automation & Curiosity

**If this project inspired you or helped you learn something new, consider giving it a ⭐ on GitHub!**

Made with ❤️ by **Hamna Shahid**

</div>