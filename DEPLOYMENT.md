# Portfolio deployment guide

This guide records the current public deployment state and the remaining steps for the projects that have not yet been published.

## 1. Existing Streamlit applications

The following eight Streamlit URLs are listed as published applications in the portfolio. The GitHub Actions workflow `.github/workflows/portfolio-deployment-smoke.yml` checks their `/_stcore/health` endpoint daily and whenever the deployment register changes.

| Project | Public application |
|---|---|
| AI Evaluation & QA | https://trevorsixey-ai-evaluation.streamlit.app |
| Advanced Data Analytics | https://data-analytics-predictive-modelling-hujhha6c72unu37turjjf5.streamlit.app |
| Banking Audit | https://banking-audit-fraud-detection-yfjy5mnsfpokxapqcthmdc.streamlit.app |
| Enterprise MLOps | https://enterprise-mlops-model-governance-h7qdjdxnneqz6jkhvtbfsd.streamlit.app |
| Distributed Data Engineering | https://distributed-data-engineering-platform-txm65vhyk9jnyhh3ekvbje.streamlit.app |
| CIVICSHIELD | https://civicshield-nairobi-urban-resilience-egjyu9p2qdovkbzmwnj7nq.streamlit.app |
| Autonomous Research Lab | https://autonomous-multi-agent-ai-research-lab-duf6guwddhqxlem6hvuzvq.streamlit.app |
| ORION AI | https://orion-enterprise-decision-intelligence-uvgg9dazrf2mgpfxfzdyrq.streamlit.app |

A passing smoke check means that an anonymous visitor received the application page with HTTP 200 and a non-empty response. A login-required result means the URL redirected to Streamlit authentication. A passing check still does not prove that every interactive workflow, chart, download or data operation works correctly.

### Make the eight existing apps publicly viewable

For each app in the table above:

1. Sign in to [Streamlit Community Cloud](https://share.streamlit.io).
2. Open the workspace containing the app.
3. Select the three-dot menu beside the app and choose **Settings**.
4. Open **Sharing**.
5. Under **Who can view this app**, choose **This app is public and searchable**.
6. Save the change.
7. Re-run the [portfolio deployment smoke checks](https://github.com/trevorsixey-svg/trevorsixey-svg/actions/workflows/portfolio-deployment-smoke.yml).

You can also open the app while signed in, select **Share**, and choose **Make this app public**. Only app developers can change this setting. See the official [Streamlit sharing guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/share-your-app) and [app settings guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app/app-settings).

If an app does not appear in the workspace, verify its app entry point and custom subdomain in Streamlit Community Cloud before changing the portfolio link.

## 2. Streamlit applications ready to publish

These projects already have a root-level `app.py` and `requirements.txt`.

### SENTINEL AI

[Open the Streamlit Community Cloud deployment flow](https://share.streamlit.io/deploy?repository=trevorsixey-svg%2Fai-cybersecurity-threat-intelligence&branch=main&mainModule=app.py)

- Repository: `trevorsixey-svg/ai-cybersecurity-threat-intelligence`
- Branch: `main`
- Main file: `app.py`
- Dependencies: `requirements.txt`
- Keep `SENTINEL_ALLOW_MUTATIONS=false` for a public demonstration.
- Use synthetic or explicitly authorised flow data only.

### FEDERATE AI

[Open the Streamlit Community Cloud deployment flow](https://share.streamlit.io/deploy?repository=trevorsixey-svg%2Ffederated-learning-privacy-platform&branch=main&mainModule=app.py)

- Repository: `trevorsixey-svg/federated-learning-privacy-platform`
- Branch: `main`
- Main file: `app.py`
- Dependencies: `requirements.txt`
- The included experiments use synthetic data and require no paid model provider.

For each app, sign in to Streamlit Community Cloud, authorise access to the GitHub repository, confirm the branch and main file, and select Deploy. The resulting public URL should then be added to the project README and this deployment register.

## 3. Next.js frontends

Three separate Next.js frontends are present in GitHub and their type-check/build workflows pass. They are source-ready, but they are not yet confirmed as public deployments.

| Project | Vercel root directory | Required API environment variable |
|---|---|---|
| ORION AI | `frontend` | `ORION_API_URL` |
| SENTINEL AI | `frontend` | `SENTINEL_API_URL` |
| Autonomous Research Lab | `frontend` | `RESEARCH_API_URL` |

For each frontend:

1. Open [Vercel New Project](https://vercel.com/new) and sign in.
2. Import the existing GitHub repository; do not create a duplicate repository.
3. Set the Root Directory to `frontend` and keep the Next.js framework preset.
4. Use `npm install` and `npm run build` (Vercel normally detects these automatically).
5. Add the matching API environment variable with the base URL of the separately deployed HTTPS FastAPI service. Do not append `/docs`, `/health` or another route.
6. Deploy a preview first, test it, then promote it to production.

### FastAPI service entry points

| Project | Start command | Health endpoint |
|---|---|---|
| ORION AI | `uvicorn orion.api:app --host 0.0.0.0 --port $PORT` | `/health` |
| SENTINEL AI | `uvicorn sentinel_ai.api:app --host 0.0.0.0 --port $PORT` | `/health` |
| Autonomous Research Lab | `uvicorn research_lab.api:app --host 0.0.0.0 --port $PORT` | `/health` |

The API service must be deployed separately from the Next.js frontend. The frontend cannot use the Streamlit URL as its API base URL.

## 4. Public-demo safety and persistence checks

The current APIs are portfolio demonstrations and do not provide authenticated user accounts. Before exposing the FastAPI services publicly:

- Add per-IP request rate limits and sensible request-size limits.
- Keep customer dataset uploads disabled unless the service is private and access-controlled.
- Keep SENTINEL mutations disabled on a public demo unless the write workflow is deliberately enabled and protected.
- Confirm that only synthetic demonstration data is used.
- Decide whether SQLite data may be temporary. Free hosting filesystems can be ephemeral; ORION, SENTINEL and Research Lab use SQLite for some state. A service restart can therefore erase saved runs, uploaded datasets, cases or notes unless persistent storage is configured.
- Do not treat self-reported actor names in ORION governance as authenticated identities or production authorisation.

The current portfolio preference is to avoid paid infrastructure and unnecessary login systems. The Next.js frontends should therefore remain marked as deployment-pending until a suitable no-cost hosting configuration, API URL and public-demo safeguards are confirmed.

## 5. Verification checklist

- [ ] Open each published Streamlit app in a browser and confirm the main dashboard renders.
- [ ] Exercise at least one core workflow and one download in each app.
- [ ] Confirm the GitHub deployment health workflow reports HTTP 200.
- [ ] Deploy SENTINEL AI and FEDERATE AI to Streamlit Community Cloud and record their resulting URLs.
- [ ] Add public-demo safeguards and decide the persistence policy for each FastAPI service.
- [ ] Deploy the three Next.js frontends to Vercel with their matching HTTPS API URLs.
- [ ] Verify frontend-to-API connectivity, refresh behaviour, exports and mobile layout.
- [ ] Update the profile README with the final public URLs and deployment status.
