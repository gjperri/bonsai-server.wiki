## Bonsai Server Stack & Explanations

This project is a full-stack personal finance tool that connects to a user's investment accounts (via Plaid) to retrieve real-time portfolio holdings and analyze their financial health using AI models (LangChain + LLMs). The system provides daily insights and recommendations based on asset allocation, diversification, and risk exposure.

## Tech Stack
### Frontend
* React (TypeScript)
* Tailwind CSS
* Recharts for data visualization
* Plaid Link SDK

### Backend
* Python (FastAPI)
* Plaid API (sandbox + live mode)
* LangChain + OpenAI API (LLM analysis)
* PostgreSQL (via Supabase or Railway)

### Architecture
* 3-tier architecture (Frontend → API → Services/DB)
* Scheduled tasks for daily analysis
* Auth via Firebase or Auth0 (JWT)
