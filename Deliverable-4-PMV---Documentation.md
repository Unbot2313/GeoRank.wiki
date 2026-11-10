# Deliverable 4: PMV + Documentation

# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

## 1.2. Data Analytics Requirement Validation

## 1.3. Project Requirements

## 1.4. Deployment Validation

# 2. System design

## 2.1. Deployment View
<img width="1000" alt="Untitled Diagram drawio(3)" src="https://github.com/user-attachments/assets/1b4129d5-4a17-4331-bafa-f588dcca0bc2" />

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

## Technical limitators

* The system currently cannot handle high user traffic due to its database structure. If two different users attempt to perform an analysis simultaneously, errors are likely.

* Because of the current request structure, where all actions are performed linearly, wait times tend to be quite long.

* Currently, the design relies on the free API plans provided by AI vendors and their respective limitations. Therefore, the maximum number of requests a user can make depends on the total number of calls made.

## Functional limitations

* While the rankings tend to agree on fundamental aspects after analysis, they are not standardized and may generate two different scores for the same website.

* Users are classified according to their company without administrative validation to determine whether a user currently belongs to a specific brand.

* Although the program includes a "paid user" category that grants access to exclusive features such as unlimited analysis, this category is not accessible through the website.

## Features that were planned but not completed.

* As we mentioned previously, the premium mode, although it exists in practice, is not accessible within the program due to security concerns regarding payments and their validation. Although it serves as a function, it must be inserted directly into the database.

## Future enhancements that could increase the value of the system

* Payment for APIs that provide a greater range of capabilities to handle a higher volume of users.

* Updating the current database model and pipeline structure to execute multiple requests simply and securely.

* Validations and administrative roles within companies for access to reports.

* Integrating the premium plan into the website so that the option is finally accessible and generates revenue.

# 7. Project Management

## 7.1. Backlog

## 7.2. Weekly Meetings

## 7.3. Retrospective

# 8. Sprint Review