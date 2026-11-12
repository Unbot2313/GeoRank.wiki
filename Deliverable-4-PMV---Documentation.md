# Deliverable 4: PMV + Documentation

**Documentation snapshot:** 11 November 2026

**Source revision reviewed:** [`c39aabb`](https://github.com/Unbot2313/GeoRank/commit/c39aabb1e9b4ef348d6be34cb46127824cfc5e6f)

**Repository:** [github.com/Unbot2313/GeoRank](https://github.com/Unbot2313/GeoRank)

This page documents the product and implementation available at the source
revision above. Requirements marked as partial or pending are intentionally kept
visible instead of being presented as completed.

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

The requirements specification does not define a separate product-analytics
dashboard or a statistical experiment. GeoRank does store operational data for
each analysis, but this is used for history and reporting rather than aggregated
analytics. Therefore, this deliverable makes no unsupported claim about model
accuracy or model superiority.

| Observable data | Stored in | Use in the product | Validation status |
|---|---|---|---|
| Analysis status and error message | `Analysis.status`, `Analysis.error_message` | Distinguish pending, completed and failed analyses | Implemented and visible in history |
| Three scores | `Score.visibility_score`, `readability_score`, `citability_score` | Results, PDF and score history | Implemented and visible in results |
| Selected AI model | `Analysis.ai_model` | Identify which provider/model generated a result | Implemented and visible in results and history |
| Historical scores | `Analysis.created_at` plus related `Score` | Track the same website over time | Implemented in score history |
| Usage limit | `UserProfile.plan_type` and completed analyses | Enforce three successful free analyses per day | Implemented; no analytics dashboard |

The project does not currently collect a labeled dataset, user conversion data, or
ground-truth citations from AI assistants. A future evaluation should define a
fixed website sample, prompts, a scoring rubric and comparison metrics before
making claims about quality.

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
| PR03 | Enable features for users with a paid plan | **Partial** | Sprint 1 | Alessandro |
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
* **Deployment target:** AWS Linux server.
* **Protocol:** HTTP for the current academic demonstration. The URL must be
  revalidated immediately before the presentation; this is not documented as a
  production HTTPS deployment.
* **Required external services:** Gemini API, Groq API for the alternative models,
  and n8n for configured email notifications.

* **Screenshots:**

<img width="1000"  alt="p1" src="https://github.com/user-attachments/assets/141992c1-cedb-456e-b608-23c3104054a4" />
<img width="1000" alt="p2" src="https://github.com/user-attachments/assets/411e1712-bb55-4b81-a720-0625586d57ee" />
<img width="1000"  alt="p3" src="https://github.com/user-attachments/assets/6fbff779-dfd6-42fd-8971-5333347a9f5c" />
<img width="1000" alt="p4" src="https://github.com/user-attachments/assets/97d34f00-86e1-4c23-b11a-38232ef0b558" />

The Sprint 4 demo should additionally show the selected AI model, the score
guidance, the custom 404 page and the email/PDF flow because those behaviors are
not all visible in the four screenshots.

### Deployment configuration

The following variables are required for a complete deployment. Values and secrets
must be stored in the server environment, never in the wiki or in Git:

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django signing and session secret |
| `DJANGO_DEBUG` | Must be `False` outside local development |
| `DJANGO_ALLOWED_HOSTS` | Allowed server hostnames/IPs |
| `GEMINI_API_KEY` | Gemini analysis provider |
| `GROQ_API_KEY` | GPT-OSS and Qwen analysis provider |
| `SITE_URL` | Base URL used in report and password-reset links |
| `N8N_WEBHOOK_URL` | Password-reset workflow endpoint |
| `N8N_ANALYSIS_WEBHOOK_URL` | Analysis-ready email/PDF workflow endpoint |
| `N8N_WEBHOOK_SECRET` | Shared secret sent to n8n |

When n8n is not configured, local development falls back to Django's configured
email backend. The environment used for the demonstration must state which backend
is active.

# 2. System design

## 2.1. Deployment View
<img width="1000" alt="Untitled Diagram drawio(3)" src="https://github.com/user-attachments/assets/1b4129d5-4a17-4331-bafa-f588dcca0bc2" />

GeoRank runs as a single Django application on a Linux server. Client devices —
desktop and mobile browsers — reach it over HTTP in the current academic
deployment. The server fetches the customer website, calls the selected AI
provider, generates a PDF when requested, and calls n8n for configured email
workflows.

| Node | Technology | Version |
|---|---|---|
| Client device | Browser on Windows, macOS, Linux, Android or iOS | Any modern version |
| GeoRank server | Linux | — |
| | Python | 3.13.9 (requires 3.12 or higher) |
| | uv | 0.9.11 |
| | git | 2.43.0 |
| Application | Django with `analysis`, `accounts`, `reports` and `notifications` apps | 6.0.7 |
| Libraries | beautifulsoup4 | 4.15.0 |
| | requests | 2.34.2 |
| | google-genai | 2.16.0 |
| | python-dotenv | 1.2.2 |
| | reportlab | 5.0.1 |
| | pillow | 12.3.0 |
| Database | SQLite | 3.50.4 |
| External services | Analyzed customer website | — |
| | Gemini API, code model alias `gemini-flash-latest` | — |
| | Groq API, model `openai/gpt-oss-120b` | — |
| | Groq API, model `qwen/qwen3.8-27b` | — |
| | n8n (webhook workflows): analysis-ready report email and password reset email | — |


## 2.2. Implementation View

GeoRank uses Django's MVT structure with application services for the external
providers. The request is synchronous: the user submits a URL, the scraper fetches
and extracts the page, the selected provider returns structured JSON, and the
pipeline stores the scores and recommendations before redirecting to the result.

<img width="1561" height="846" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/a6f5a7b5-afcf-47c8-9f4f-dd569456bb83" />


| Component | Responsibility | Main implementation |
|---|---|---|
| `analysis` | URL validation, scraping, AI analysis, history, score history, competitors and comparisons | `analysis/forms.py`, `analysis/views.py`, `analysis/services/` |
| `accounts` | Registration, login, logout, profiles, company association, plans and password recovery | `accounts/forms.py`, `accounts/views.py`, `accounts/models.py` |
| `reports` | Generate and download a completed analysis as PDF | `reports/services/pdf.py`, `reports/views.py` |
| `notifications` | Send password-reset and analysis-ready events to n8n | `notifications/services/n8n.py` |
| `georank` | Settings, URL routing, home redirect and custom 404 handler | `georank/settings.py`, `georank/urls.py` |

### Analysis flow

1. An authenticated user submits a normalized URL and selects Gemini, GPT-OSS or
   Qwen.
2. The view checks the free-plan limit for the user's own analyses.
3. The pipeline creates a pending `Analysis` and calls the scraper.
4. The selected provider returns three scores and recommendation lists.
5. `Score` and `Recommendation` records are created and the analysis becomes
   completed. Exceptions are stored as a failed analysis with an error message.
6. A completed main-site analysis can trigger the analysis-ready email workflow;
   competitor analyses do not send that notification.
7. The result page exposes the scores, recommendations, PDF export, score history
   and competitor comparison.

### Access-control rule

Reports are visible to the owner. If the owner belongs to a `Company`, other users
in that same company can access the company's reports; users without a company only
see their own reports. The editable `company_name` profile field does not itself
grant company membership. Company membership currently requires database/admin
assignment and has no self-service administrative workflow.

## 2.3. Data Model
<img width="1000" alt="GeoRank data model" src="https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/data-model-sprint4.png" />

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

The final implementation contains guidance on the Analyze page and a “How to read
your scores” explanation on the result page. The following walkthrough validates
the usability requirements against the implemented interface.

| Task | Expected behavior | Evidence in the implementation | Status |
|---|---|---|---|
| Register and log in | A new user can create an account and authenticate | Account templates, forms and views | Implemented |
| Submit a website | The user can enter a URL, select an AI model and receive validation feedback | Analyze form and result flow | Implemented |
| Understand results | The three scores and their meaning are explained in plain language | Result guidance box and score labels | Implemented |
| Find previous work | The user can open previous analyses and score history | History and score-history views | Implemented |
| Compare competitors | The user can register competitors and see a ranking | Competitor and comparison views; maximum ten competitors per user | Implemented |
| Export and receive a report | The user can download a PDF and, when configured, receive an email | Reports app and n8n/email integration | Implemented; deployment-dependent |
| Recover an account | The user can request and complete a password reset | Django password-reset flow and email/n8n integration | Implemented; deployment-dependent |
| Navigate a missing page | An unavailable route shows a custom 404 page with a route back to the app | `analysis/templates/404.html` and `handler404` | Implemented |

No formal participant study, satisfaction survey or task-time dataset is stored in
the repository. Consequently, UR06 should not be described as statistically
validated. The current evidence is an implementation walkthrough; a future
usability study should record participant profile, task completion, time, errors,
assistance required and satisfaction score.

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

The repository also contains:

| Artifact | Purpose |
|---|---|
| `uv.lock` and `requirements.txt` | Reproducible dependency installation |
| `.env.example` | Environment-variable template; values must be reviewed before production use |
| Django migrations | Database schema history |
| `accounts/tests.py`, `analysis/tests.py`, `notifications/tests.py`, `georank/tests.py` | Automated checks for password recovery, access control, PDF export, notifications, multi-AI selection and the custom 404 page |
| `reports/tests.py` | Reserved for report-specific tests; currently contains no independent test cases |

The recommended local verification command is:

```bash
uv run python manage.py test
```

The final presentation should record the command result and the revision tested.


# 5. Executive Project Infographic

<img width="1000" alt="GeoRank executive project infographic" src="https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/georank-infographic.png" />

[Open the infographic at full size](https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/georank-infographic.png)

# 6. Limitations and Future Work

## Technical limitators

* The system currently cannot handle high user traffic due to its database structure. If two different users attempt to perform an analysis simultaneously, errors are likely.

* Because of the current request structure, where all actions are performed linearly, wait times tend to be quite long.

* The analysis pipeline is synchronous and does not use a background job queue.
  Scraping and AI calls can therefore hold the web request open.

* Currently, the design relies on the free API plans provided by AI vendors and their respective limitations. Therefore, the maximum number of requests a user can make depends on the total number of calls made.

* The example deployment is exposed over HTTP and uses an IP address. HTTPS,
  reverse-proxy configuration, process supervision, backups and monitoring are not
  part of the documented academic deployment.

## Functional limitations

* While the rankings tend to agree on fundamental aspects after analysis, they are not standardized and may generate two different scores for the same website.

* Users are classified according to their company without administrative validation to determine whether a user currently belongs to a specific brand.

* Although the program includes a "paid user" category that grants access to exclusive features such as unlimited analysis, this category is not accessible through the website.

* AI-provider scores are heuristic outputs. They are not standardized measurements
  and should not be interpreted as a guarantee that an assistant will recommend a
  business.

## Features that were planned but not completed.

* As we mentioned previously, the premium mode, although it exists in practice, is not accessible within the program due to security concerns regarding payments and their validation. Although it serves as a function, it must be inserted directly into the database.

* The open issue [#91](https://github.com/Unbot2313/GeoRank/issues/91) duplicates
  the completed FR32 issue [#90](https://github.com/Unbot2313/GeoRank/issues/90).
  The backlog should be cleaned so that the final traceability table has one source
  of truth for the custom 404 requirement.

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
