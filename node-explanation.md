# 🔄 Node Explanation

# AI Travel Planner & Smart Itinerary Generator

This document explains the purpose of every node used in the workflow.

The project is designed using a modular workflow architecture, where each node performs a specific responsibility before passing data to the next stage.

---

# Workflow Overview

```
Google Form
      │
      ▼
Travel Request Intake
      │
      ▼
Validate Travel Request
      │
      ▼
Generate Request ID
      │
      ▼
Prepare Travel Data
      │
      ▼
Request Logging
      │
      ▼
AI Agent
      │
      ▼
Weather Service
      │
      ▼
Generate Travel Itinerary
      │
      ▼
Edit Fields
      │
      ▼
Gmail
```

---

# Main Workflow Nodes

---

## 1. Travel Request Intake

### Node Type

Google Forms Trigger

### Purpose

Starts the workflow whenever a traveler submits the Google Form.

### Input

Travel request submitted by the user.

### Output

Traveler information including:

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

---

## 2. Validate Travel Request

### Node Type

IF Node

### Purpose

Validates that all required fields are present before processing the request.

### Checks

- Destination exists
- Email exists
- Budget exists
- Travel dates exist

### Output

True → Continue workflow

False → Stop execution

---

## 3. Generate Request ID

### Node Type

Edit Fields

### Purpose

Creates a unique travel request identifier.

### Example

```
TR-20260718-001
```

### Benefits

- Easier tracking
- Unique reference
- Better logging

---

## 4. Prepare Travel Data

### Node Type

Edit Fields

### Purpose

Formats the incoming data into a clean structure before passing it to downstream nodes.

### Responsibilities

- Rename fields
- Organize traveler data
- Normalize values
- Remove unnecessary fields

---

## 5. Request Logging

### Node Type

Google Sheets

### Purpose

Stores every travel request for future reference.

### Stored Information

- Request ID
- Traveler Name
- Email
- Destination
- Budget
- Dates
- Status
- Timestamp

---

## 6. AI Agent

### Node Type

AI Agent

### Purpose

Acts as the brain of the system.

Analyzes traveler preferences and generates a personalized itinerary.

### Input

- Destination
- Budget
- Travel Style
- Hotel Preference
- Transportation
- Food Preference
- Interests
- Weather
- Additional Notes

### Output

- Trip Summary
- Day-by-Day Itinerary
- Attractions
- Hotels
- Restaurants
- Packing Tips
- Travel Tips
- Transportation Advice

---

## 7. Weather Service Tool

### Node Type

Execute Workflow

### Purpose

Calls a reusable workflow that retrieves live weather information.

### Returns

- Destination
- Country
- Weather Overview
- Maximum Temperature
- Minimum Temperature
- Time Zone

---

## 8. Edit Fields

### Node Type

Edit Fields

### Purpose

Formats the AI response into a clean structure before sending the email.

### Fields

- Trip Summary
- Weather Overview
- Day-by-Day Itinerary
- Hotels
- Restaurants
- Attractions
- Packing Tips
- Transportation
- Travel Tips

---

## 9. Gmail

### Node Type

Gmail

### Purpose

Sends the completed itinerary to the traveler automatically.

### Email Includes

- Personalized greeting
- Trip summary
- Weather overview
- Daily itinerary
- Hotel recommendations
- Restaurant recommendations
- Attractions
- Packing tips
- Travel advice

---

# Weather Service Workflow

The Weather Service is an independent reusable workflow.

---

## 1. When Executed by Another Workflow

### Purpose

Receives the destination from the main workflow.

### Example Input

```
Destination = Paris
```

---

## 2. Get Coordinates

### Node Type

HTTP Request

### API

Open-Meteo Geocoding API

### Purpose

Converts a destination name into geographic coordinates.

### Example

Input

```
Paris
```

Output

```
Latitude

Longitude

Country
```

---

## 3. Validate Coordinates

### Node Type

IF

### Purpose

Ensures that valid coordinates were returned before requesting weather data.

### True

Continue workflow

### False

Stop workflow

---

## 4. Get Weather Forecast

### Node Type

HTTP Request

### API

Open-Meteo Forecast API

### Purpose

Retrieves weather information using latitude and longitude.

### Returned Data

- Maximum Temperature
- Minimum Temperature
- Time Zone
- Daily Forecast

---

## 5. Edit Fields

### Purpose

Creates a simplified weather response for the AI Agent.

### Final Output

```
Destination

Country

Maximum Temperature

Minimum Temperature

Weather Overview

Time Zone
```

---

# Data Flow

```
Google Form

↓

Validation

↓

Request ID

↓

Google Sheets

↓

AI Agent

↓

Weather Service

↓

Travel Itinerary

↓

Gmail
```

---

# Node Categories

| Category | Nodes |
|----------|-------|
| Trigger | Google Forms Trigger |
| Validation | IF |
| Data Processing | Edit Fields |
| Storage | Google Sheets |
| AI | AI Agent |
| Workflow Reuse | Execute Workflow |
| External APIs | HTTP Request |
| Communication | Gmail |

---

# External Services

| Service | Purpose |
|----------|----------|
| Google Forms | Collect traveler requests |
| Google Sheets | Store travel requests |
| Gmail | Deliver itineraries |
| Groq LLM | Generate AI responses |
| Open-Meteo | Weather forecasts |
| OpenStreetMap | Location-based recommendations |

---

# Design Principles

This workflow follows several key design principles:

### Modular Design

The Weather Service is separated into its own workflow for reuse.

---

### Single Responsibility

Each node performs one clearly defined task.

---

### Reusability

Independent workflows can be reused across multiple projects.

---

### Scalability

Additional APIs and services can be integrated without redesigning the workflow.

---

### Automation

The entire travel planning process runs automatically after a single form submission.

---

# Summary

The workflow transforms a simple travel request into a fully personalized itinerary through a sequence of intelligent automation steps.

From collecting traveler information and validating inputs to retrieving live weather data, generating AI-powered recommendations, and delivering the final itinerary by email, each node contributes to a seamless and efficient end-to-end automation process.