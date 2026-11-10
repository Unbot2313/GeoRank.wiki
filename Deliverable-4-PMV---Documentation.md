# Deliverable 4: PMV + Documentation

# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

## 1.2. Data Analytics Requirement Validation

## 1.3. Project Requirements

## 1.4. Deployment Validation

# 2. System design

## 2.1. Deployment View
<img width="2532" height="972" alt="Untitled Diagram drawio(3)" src="https://github.com/user-attachments/assets/1b4129d5-4a17-4331-bafa-f588dcca0bc2" />

GeoRank runs as a single Django application on a Linux server. Client devices —
desktop and mobile browsers — reach it over HTTP. The server itself talks over HTTP
to two external endpoints: the customer website being analyzed, and the Gemini API. 
GeoRank also uses an n8n workflow for sending automated emails, which connects from an external device.

| Node | Technology | Version |
|---|---|---|
| Client device | Browser on Windows, macOS, Linux, Android or iOS | Any modern version |
| GeoRank server | Linux | — |
| | Python | 3.13.9 (requires 3.12 or higher) |
| | uv | 0.9.11 |
| | git | 2.43.0 |
| Application | Django, with the `analysis` and `accounts` apps | 6.0.7 |
| Libraries | beautifulsoup4 | 4.15.0 |
| | requests | 2.34.2 |
| | google-genai | 2.16.0 |
| | python-dotenv | 1.2.2 |
| | reportlab | 5.0.1 |
| | pillow | 12.3.0 |
| Database | SQLite | 3.50.4 |
| External services | Analyzed customer website | — |
| | Gemini API, model gemini-2.5-flash | — |
| | Groq API, model gpt-oss-120 | — |
| | Groq API, model qwen3.8-27b | — |
| | n8n (webhook workflows): analysis-ready report email and password reset email | — |


## 2.2. Implementation View 

## 2.3. Data Model

# 3. Usability analysis

# 4. Repository

# 5. Executive Project Infographic

# 6. Limitations and Future Work

# 7. Project Management

## 7.1. Backlog

## 7.2. Weekly Meetings

## 7.3. Retrospective

# 8. Sprint Review