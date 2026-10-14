# Deliverable 3: More detailed architecture and new functions that provide additional value

# 1 Architecture and data
## 1.1 Deployment diagram
<img width="2532" height="972" alt="Untitled Diagram drawio(1)" src="https://github.com/user-attachments/assets/8a592465-c70c-4206-902f-a50c2b1bb546" />



## 1.2 Component diagram

## 1.3 Data model
<img width="1000" alt="GeoRank data model" src="https://raw.githubusercontent.com/wiki/Unbot2313/GeoRank/data-model.png" />

Seven tables. `analysis_analysis` carries two foreign keys: `user_id` says who owns the run, and `competitor_id` — which is nullable — distinguishes the user's own sites from competitor sites. `accounts_company` groups users so that members of the same company can see each other's reports.

| Relationship | Cardinality | Note |
|:---:|:---:|---|
| `userprofile` → `auth_user` | 1:1 | One profile per user, created on registration |
| `userprofile` → `company` | N:1 | Nullable, ON DELETE SET NULL. Members of a company share reports |
| `competitor` → `auth_user` | N:1 | Unique on (user, url), max 10 per user |
| `analysis` → `auth_user` | N:1 | Owner of the analysis |
| `analysis` → `competitor` | N:1 | Null for own sites, set for competitor sites |
| `score` → `analysis` | 1:1 | Visibility, readability and citability |
| `recommendation` → `analysis` | N:1 | Priority 1-3 and category |

# 2 Corporate Image
## 2.1 Logo 
<img width="3000" alt="georank-logo-dark" src="https://github.com/user-attachments/assets/f319e6a9-326c-466a-9a83-c9856385b929" />

## 2.2 Slogan

***"Visibility That Drives Growth."***

## 2.3 Color Palette
| Color | Hex Code | Text Color |
|---|---|---|
| <span style="background-color:#D0D3D3; color:black; padding:4px;">Light Gray</span> | `#D0D3D3` | Black |
| <span style="background-color:#97DDBC; color:black; padding:4px;">Mint Green</span> | `#97DDBC` | Black |
| <span style="background-color:#3DDC91; color:black; padding:4px;">Green</span> | `#3DDC91` | Black |
| <span style="background-color:#0E1A19; color:white; padding:4px;">Dark Green</span> | `#0E1A19` | White |
| <span style="background-color:#070F0F; color:white; padding:4px;">Very Dark Green</span> | `#070F0F` | White |

## 2.4 Integrated Visual Identity
The decision behind the colors and identity we have chosen for the project is inspired by the sense of unity and familiarity we seek to offer our suppliers, so that they understand that our purpose is to help them grow. We also aim to implement more neutral colors to allow for easy understanding of the instructions on our website.


## 2.5 Screenshots 
<img height="250" alt="Screenshot 2026-10-12 162135" src="https://github.com/user-attachments/assets/a028279b-5445-43c2-9e55-e8b303511405" />

<img height="250" alt="Screenshot 2026-10-12 162201" src="https://github.com/user-attachments/assets/6f2d9a65-00ef-4193-9f9d-073c2c9fa0ca" />

<img height="250" alt="Screenshot 2026-10-12 162526" src="https://github.com/user-attachments/assets/da526775-f976-4179-82a4-eb7e5979e6bf" />

# 3 Repository

# 4 Video

# 5 Project Management

## 5.1 Backlog

## 5.2 Weekly Meetings

## 5.3 Retrospective

# 6 Sprint Review