# Deliverable 4: PMV + Documentation

# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

The [Product Vision Board](Product-Vision-Board) defined at the start of the project is compared
below with the final product.

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | Make small businesses visible to the AI assistants their customers already ask. | Achieved | Any public website can be analyzed and gets an AI visibility, readability and citability score with recommendations to improve them (FR03–FR06, FR22–FR25). |
| Target group | Small business owners who are already online and are not technical. | Achieved | Results and recommendations use plain language, the analysis takes the company's industry sector into account (PR04), and the pages explain how to enter data and read the scores (UR07). Usability requirements UR01–UR06 were validated. |
| Needs | Understand why AI ignores them, diagnose their visibility, know what to fix and keep up with competitors. | Achieved | The three scores show the diagnosis, the prioritized recommendations say what to fix, and competitors can be registered and ranked against the user's site (FR11, FR26, up to 10 per user). |
| Product | Online presence analysis, visibility scoring, actionable recommendations and progress tracking. | Achieved | Scraping and AI analysis with three models to choose from (FR31), analysis history (FR21), score history over time (FR27), PDF reports (FR12) and email notifications (FR17, FR29). |
| Business Goals | Grow visibility in AI answers, make GEO accessible, level the field for small businesses and lead an emerging market. | Partially achieved | GEO is accessible: there is a free plan with 3 analyses per day (FR15) and the app is deployed on AWS. Not yet achieved: the paid plan cannot be bought from the website, and there are no real customers yet to measure growth in AI answers or market position. |

## 1.2. Data Analytics Requirement Validation

## 1.3. Project Requirements
| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR01 | Display authentication error for invalid credentials | Yes | Sprint 1 | Alessandro |
| FR02 | Display error for an invalid or unreachable URL | Yes | Sprint 1 | Tomás |
| FR03 | Accept a valid website URL for analysis | Yes | Sprint 1 | Tomás |
| FR04 | Generate an AI visibility score | Yes | Sprint 1 | Tomás |
| FR05 | Generate a readability and citability report | Yes | Sprint 1 | Tomás |
| FR06 | Generate prioritized recommendations | Yes | Sprint 1 | Tomás |
| FR07 | Display an error when website analysis fails | Yes | Sprint 1 | Tomás |
| FR08 | Register a user account | Yes | Sprint 1 | Alessandro |
| FR09 | Authenticate a user with valid credentials | Yes | Sprint 1 | Alessandro |
| FR10 | Restrict dashboard access to authenticated users | Yes | Sprint 1 | Alessandro |
| FR11 | Compare visibility scores with competitors | Yes | Sprint 2 | Tomás |
| FR12 | Export an analysis report as PDF | Yes | Sprint 2 | Miguel |
| FR13 | Validate password strength during registration | Yes | Sprint 1 | Alessandro |
| FR14 | Confirm successful completion of an analysis | Yes | Sprint 1 | Tomás |
| FR15 | Restrict analyses after reaching the free-plan limit | Yes | Sprint 1 | Alessandro |
| FR16 | Store completed website analyses | Yes | Sprint 1 | Tomás |
| FR17 | Send an email notification when an analysis report is ready | Yes | Sprint 2 | Miguel |
| FR18 | Send a password recovery link | Yes | Sprint 2 | Miguel |
| FR19 | Update user profile information | Yes | Sprint 1 | Miguel |
| FR20 | End an authenticated user's session | Yes | Sprint 1 | Alessandro |
| FR21 | Display previous website analyses | Yes | Sprint 1 | Tomás |
| FR22 | Display the details of a selected analysis | Yes | Sprint 1 | Tomás |
| FR23 | Display the AI visibility score | Yes | Sprint 1 | Tomás |
| FR24 | Display readability and citability results | Yes | Sprint 1 | Tomás |
| FR25 | Display prioritized recommendations | Yes | Sprint 1 | Tomás |
| FR26 | Register a competitor for comparison | Yes | Sprint 2 | Tomás |
| FR27 | Display historical AI visibility scores | Yes | Sprint 1 | Miguel |
| FR28 | Sending a recovery message to the indicated email address | Yes | Sprint 3 | Alessandro |
| FR29 | Sending analysis notification via email | Yes | Sprint 3 | Alessandro |
| FR30 | Creation of a reporting application | Yes | Sprint 3 | Alessandro |
| FR31 | Integration of different AIs | Yes | Sprint 4 | Alessandro, Miguel, Tomás |
| FR32 | Add a not found page | Yes | Sprint 4 | Alessandro, Miguel, Tomás |
| PR01 | Data generated for each user | Yes | Sprint 1 | Alessandro |
| PR02 | Limitation of three analysis per day | Yes | Sprint 1 | Alessandro |
| PR03 | Enable features for users with a paid plan | Yes | Sprint 1 | Alessandro |
| PR04 | Specialized recommendations for each company | Yes | Sprint 2 | Alessandro |
| PR05 | Restrictions on access to information for members not belonging to the company | Yes | Sprint 2 | Alessandro, Miguel, Tomás |
| PR06 | Preservation of all reports produced | Yes | Sprint 1 | Tomás |
| UR01 | Complete website submission efficiently | Yes | Sprint 1 | Alessandro |
| UR02 | Present analysis results clearly | Yes | Sprint 1 | Alessandro |
| UR03 | Access main functions from the dashboard | Yes | Sprint 1 | Alessandro |
| UR04 | Provide understandable validation feedback | Yes | Sprint 1 | Alessandro |
| UR05 | Support responsive use on common screen sizes | Yes | Sprint 1 | Alessandro |
| UR06 | Achieve user satisfaction with core tasks | Yes | Sprint 1 | Alessandro |
| UR07 | Provide the necessary information to complete and understand the information on the page | Yes | Sprint 4 | Not assigned |
| UR08 | Show progress while a website is being analyzed | Yes | Sprint 3 | Tomás |
| — (Issue #74) | Limit competitor registrations per user | Yes | Sprint 2 | Tomás |

## 1.4. Deployment Validation

* **Deployment URL:** http://100.56.142.4:8000/login/

* **Screenshots:**

<img width="1000"  alt="p1" src="https://github.com/user-attachments/assets/141992c1-cedb-456e-b608-23c3104054a4" />
<img width="1000" alt="p2" src="https://github.com/user-attachments/assets/411e1712-bb55-4b81-a720-0625586d57ee" />
<img width="1000"  alt="p3" src="https://github.com/user-attachments/assets/6fbff779-dfd6-42fd-8971-5333347a9f5c" />
<img width="1000" alt="p4" src="https://github.com/user-attachments/assets/97d34f00-86e1-4c23-b11a-38232ef0b558" />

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
<img width="1000" alt="GeoRank data model" src="https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/data-model-sprint4.png" />

Seven tables. `analysis_analysis` carries two foreign keys: `user_id` says who owns the run, and `competitor_id` — which is nullable — distinguishes the user's own sites from competitor sites. `accounts_company` groups users so that members of the same company can see each other's reports.

**Change in Sprint 4:** `analysis_analysis` has a new column, `ai_model` (enum `gemini`, `gpt-oss`, `qwen`, default `gemini`), that stores which AI model performed each analysis (FR31). Analyses created before this sprint keep the default value `gemini`.

| Relationship | Cardinality | Note |
|:---:|:---:|---|
| `userprofile` → `auth_user` | 1:1 | One profile per user, created on registration |
| `userprofile` → `company` | N:1 | Nullable, ON DELETE SET NULL. Members of a company share reports |
| `competitor` → `auth_user` | N:1 | Unique on (user, url), max 10 per user |
| `analysis` → `auth_user` | N:1 | Owner of the analysis |
| `analysis` → `competitor` | N:1 | Null for own sites, set for competitor sites |
| `score` → `analysis` | 1:1 | Visibility, readability and citability |
| `recommendation` → `analysis` | N:1 | Priority 1-3 and category |

# 3. Usability analysis

# 4. Repository
**Repository:** https://github.com/Unbot2313/GeoRank

All three team members have commits in the repository, and every commit message
follows the Conventional Commits format (`feat:`, `fix:`, `chore:`, `docs:`)
describing the change it introduces.

| Member | GitHub |
|---|---|
| Tomas Ramirez Galeano | [@unbot2313](https://github.com/unbot2313) |
| Miguel Angel Alzate Osorno | [@alzate4664](https://github.com/alzate4664) |
| Alessandro Soccol Mejia | [@AlessandroSoccol](https://github.com/AlessandroSoccol) |

**requirements.txt** — lists the 34 pinned packages required to run the project. It
is generated from the lockfile, so the versions match the ones the team develops
with.

**README** — contains the instructions to run the project: prerequisites,
cloning, installing dependencies, setting the environment variables, applying
migrations, creating a superuser and starting the development server, with the
command for each step.


# 5. Executive Project Infographic

<img width="1000" alt="GeoRank executive project infographic" src="https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/georank-infographic.png" />

[Open the infographic at full size](https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/georank-infographic.png)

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

# 7 Project Management

## 7.1 Backlog
Each of the tasks completed for this project is properly marked, categorized, and assigned. 
This can be verified within the following link [Backlog](https://github.com/users/Unbot2313/projects/6)

## 7.2 Weekly Meetings
Recorded on the [Weekly Meetings](https://github.com/Unbot2313/GeoRank/wiki/Weekly-Meetings)
page. Each member answers what they did last week, what they will do this week, and
whether there are any obstacles.

## 7.3 Retrospective
### What should we continue doing

- Splitting the requirements between members and working each one on its own branch
  with a pull request, which keeps `main` always working.
- Holding the weekly meeting, including the sessions with the monitors.

### What should we start doing

- Recording the weekly meetings right after they happen, instead of writing several
  of them at once later.
- Keep project managers updated on every update made within the program, even outside of meetings.

### What should we stop doing

- Not telling us internally about repository update times that could interfere with parallel work.
- Uncoordinate the ways of making commits in the project.



# 8. Sprint Review

The Sprint Review is presented in class: a pitch by one team member and a demo of the
requirements developed in Sprint 4, using the deployed application.

## 8.1 Pitch

> Today more and more people ask ChatGPT, Gemini or Perplexity which business to choose, and
> most small businesses don't know if these assistants can find them. GeoRank solves that. You
> enter your website, choose the AI that will analyze it, and in less than a minute you get three
> scores (AI visibility, readability and citability) and a prioritized list of what to change,
> written for people who are not technical. You can compare yourself with your competitors,
> follow your progress over time, download the report as a PDF and get it by email. We started
> with one AI and a local prototype; today GeoRank works with three AI models and is deployed in
> the cloud. Next, we want to open the paid plan and support more users at the same time.
> GeoRank: visibility that drives growth.

## 8.2 Demo of the Sprint 4 requirements

| Requirement | What is shown in the demo | Presented by |
|---|---|---|
| FR31: Integration of different AIs | Analyze the same website with Gemini, GPT-OSS and Qwen, and show "Analyzed with" on the result and in the history. | Tomas |
| UR07: Information to complete and understand the page | The guidance on the Analyze page and the "How to read your scores" box on the result. | Miguel |
| FR32: Not found page | Open a URL that does not exist and show the custom page with the way back to the app. | Miguel |
| Deployment | The application running on AWS and the report-ready email sent through n8n. | Alessandro |

**Demo flow:** log in → analyze a website choosing an AI model → read the scores with the
guidance box → open the history → compare with a competitor → download the PDF → show the email
→ open a missing page.