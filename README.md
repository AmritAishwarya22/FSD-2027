# BrandBrew
**Brewing Powerful Partnerships.**
BrandBrew is a two-sided sponsorship marketplace that helps brands discover relevant events and helps event organisers reach potential sponsors.
## Problem
Brands can struggle to find events that fit their campaign goals. Smaller event organisers may find it difficult to reach sponsors, and the process often depends on personal contacts and scattered communication.
## Proposed solution
BrandBrew brings brand campaigns, event listings, recommendations and sponsorship proposals into one platform.
## Target users
- **Brands:** companies promoting products or services.
- **Event organisers:** college fest committees, concert organisers and other event teams seeking sponsors.
- **Admin:** manages platform users and listings.
## MVP features
1. Separate registration and role-based dashboards.
2. Brand campaigns with budget, goals, target audience and location.
3. Event listings with category, audience details, reach and sponsorship packages.
4. Search and recommendations for both sides.
5. Sponsorship proposal submission.
6. Proposal status: `Pending`, `Accepted` or `Rejected`.
## AI feature
A Python-based matching score compares audience fit, event category, budget, location and reach. The Google Gemini API generates a short, human-readable explanation of why a suggested brand-event match may be suitable. The score is calculated by the application; Gemini explains the result and does not invent the score.
## Technology stack
- Frontend: React
- Backend: Python + FastAPI
- Database: PostgreSQL
- Matching: Python
- Match explanation: Google Gemini API
- Version control: Git + GitHub
## High-level workflow
1. A brand creates a campaign, or an organiser publishes an event.
2. BrandBrew compares campaign and event details.
3. The recommendation screen shows a match score and explanation.
4. A brand or organiser submits a sponsorship proposal.
5. The receiving party accepts or rejects it; the proposal status is updated.
## Repository structure
```text
BrandBrew/
├── frontend/          # React application
├── backend/
│   └── app/            # FastAPI application
├── docs/               # Project notes and diagrams
├── .env.example
├── .gitignore
└── README.md
```
## Local setup (planned)
The frontend and backend setup instructions will be added as the implementation is built. Do not put API keys or passwords in source control. Copy `.env.example` to `.env` locally and add your own credentials.
## Current status
Week 1 project setup / MVP planning. This repository is a starter scaffold; features are not implemented yet.
## Author
Amrit Raj

