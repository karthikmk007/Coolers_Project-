# CRACKED | Product Discovery & Recommendation System

A mobile-first full-stack portfolio project exploring catalogue discovery, reviews, personal tracking, barcode-assisted lookup and machine-learning recommendations for Ontario's cooler retail market.

## Engineering overview

| Layer | Implementation |
| --- | --- |
| Web application | Next.js, React, TypeScript, Tailwind CSS |
| Data and identity | Supabase / PostgreSQL, authentication |
| Client state | TanStack Query, Zustand |
| Recommendation API | Python, FastAPI, scikit-learn, SentenceTransformers |
| Data workflows | Python ingestion scripts, preprocessing and model training |

```mermaid
flowchart TD
    A[Next.js application] --> B[Supabase data and auth]
    A --> C[FastAPI recommendation service]
    C --> D[Semantic text embeddings]
    C --> E[Hybrid similarity model]
    E --> F[Content features and user-item matrix]
    G[Ingestion and preprocessing] --> B
    G --> F
```

## Recommendation approaches

- **Semantic search:** SentenceTransformer embeddings and cosine similarity for free-text product queries.
- **Content-based filtering:** Category, price and ABV feature similarity.
- **Collaborative filtering:** User-item rating matrix.
- **Hybrid recommendations:** Weighted combination of content and collaborative similarity.

The training script and model artifacts are in [ml/](ml/). The API implementation is in [api/main.py](api/main.py). No independently verified accuracy or production-scale performance is claimed.

## Run locally

```bash
git clone https://github.com/karthikmk007/Coolers_Project-.git
cd Coolers_Project-
npm ci
cp .env.example .env.local
npm run dev
```

Configure a Supabase project and its environment variables before using data-backed features. Open http://localhost:3000. See [DEPLOYMENT.md](DEPLOYMENT.md) for additional setup guidance.

The recommendation API is optional for the web application:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn api.main:app --port 8000
```

## API surface

| Endpoint | Purpose |
| --- | --- |
| GET /health | Service and engine health |
| GET or POST /recommend | Semantic recommendations |
| GET or POST /recommend/hybrid | Hybrid product recommendations |

Administrative embedding and retraining routes require security review before public exposure.

## Project status and limitations

Independent prototype; not affiliated with or endorsed by LCBO. Deployment, model quality, data provenance, access controls, privacy and responsible-use requirements need validation. Do not load untrusted pickle artifacts. Keep service-role credentials server-side only and never commit them.
