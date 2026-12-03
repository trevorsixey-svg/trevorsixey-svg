# Portfolio deployment guide

Last verified: 2 December 2026.

## 1. Public Streamlit applications

### GradeHelperAI-inspired design rollout

All ten Streamlit applications now use the shared portfolio design system in their live app code:

- White navigation rail with navy text and blue active states.
- Navy-to-blue hero panels with warm gold highlights.
- Manrope headings and DM Sans body typography.
- Refined KPI cards, chart surfaces, tabs, buttons and form controls.
- Responsive spacing and focus/hover states.
- Higher-contrast sidebar captions, helper text and navigation labels.
- White labels on blue primary actions, dark labels on pale secondary actions, and readable input, tab, alert, table and code text.
- Native Streamlit theme tokens aligned to the same blue, light-canvas and white-surface palette.

Each project retains its own identity, accent colour and specialist dashboard. The changes are presentation-only; analytical logic, model behaviour, datasets, exports and application workflows are unchanged.

**Live visual QA:** On 2 December 2026, a headless Chromium test opened all ten apps, inspected the embedded Streamlit application frame (not the outer wrapper), and verified the white sidebar, branded hero, product identity card and main heading. All ten passed. KPI cards were also detected where the app exposes them.

[Open the original visual QA run and screenshots](https://github.com/trevorsixey-svg/trevorsixey-svg/actions/runs/46836017996). [Open the contrast-repair verification and updated screenshots](https://github.com/trevorsixey-svg/trevorsixey-svg/actions/runs/46840024770).


All ten Streamlit applications are listed on the public [Streamlit profile](https://share.streamlit.io/user/trevorsixey-svg).

GitHub Actions used Playwright/Chromium to open the public profile, discover its actual app links, and then test every app in a separate fresh browser context with no Streamlit login cookies. All ten applications returned HTTP 200 without redirecting to Streamlit sign-in.

| Project | Public application | Result |
|---|---|---|
| AI Evaluation & QA | https://trevorsixey-ai-evaluation.streamlit.app/ | Public |
| Advanced Data Analytics | https://data-analytics-predictive-modelling-hujhha6c72unu37turjjf5.streamlit.app/ | Public |
| Banking Audit | https://banking-audit-fraud-detection-yfjy5mnsfpokxapqcthmdc.streamlit.app/ | Public |
| Enterprise MLOps | https://enterprise-mlops-model-governance-h7qdjdxnneqz6jkhvtbfsd.streamlit.app/ | Public |
| Distributed Data Engineering | https://distributed-data-engineering-platform-txm65vhyk9jnyhh3ekvbje.streamlit.app/ | Public |
| CIVICSHIELD | https://civicshield-nairobi-urban-resilience-egjyu9p2qdovkbzmwnj7nq.streamlit.app/ | Public |
| Autonomous Research Lab | https://autonomous-multi-agent-ai-research-lab-duf6guwddhqxlem6hvuzvq.streamlit.app/ | Public |
| ORION AI | https://orion-enterprise-decision-intelligence-uvgg9dazrf2mgpfxfzdyrq.streamlit.app/ | Public |
| SENTINEL AI | https://ai-cybersecurity-threat-intelligence-i6okpmivokind23ewlfcey.streamlit.app/ | Public |
| FEDERATE AI | https://federated-learning-privacy-platform-dcxr5s2xpj4utqybhvx7tw.streamlit.app/ | Public |

**Public-access verification:** [10/10 applications opened anonymously](https://github.com/trevorsixey-svg/trevorsixey-svg/actions/runs/46831206598). **Visual verification:** [10/10 embedded dashboards passed the design-shell checks](https://github.com/trevorsixey-svg/trevorsixey-svg/actions/runs/46836017996).

The workflow runs daily and supports manual dispatch. It discovers app URLs from the Streamlit profile instead of relying on manually maintained slugs, then uses isolated browser contexts to check anonymous access. HTTP 200 and the absence of a login redirect confirm public page access; they do not replace functional testing of every dashboard, export or data operation.

## 2. Streamlit deployment maintenance

The ten apps are already deployed. No additional Streamlit deployment is required for SENTINEL AI or FEDERATE AI.

To change whether an app is public, open its app settings in [Streamlit Community Cloud](https://share.streamlit.io), go to **Sharing**, and select **This app is public and searchable** under **Who can view this app**. The public profile visibility is a separate profile-display setting; the app's sharing permission controls whether visitors can open the app without signing in.

Official guidance: [Share your app](https://docs.streamlit.io/deploy/streamlit-community-cloud/share-your-app).

## 3. Next.js frontends

Three Next.js frontends (ORION AI, SENTINEL AI and Autonomous Research Lab) are source-ready; their type-check and production-build workflows pass, but their public production deployments remain pending. NEXUS EARTH is a fourth, separate Next.js application with a successful Vercel preview deployment.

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
5. Add the matching environment variable with the base URL of the separately deployed HTTPS FastAPI service. Do not append `/docs`, `/health` or another route.
6. Deploy a preview first, test it, then promote it to production.

### NEXUS EARTH preview

NEXUS EARTH is deployed separately from the three API-backed frontends above. Its current research-preview build uses the repository root as the Vercel root directory and does not require a user API key for the configured public NASA EONET, USGS and NASA GIBS sources.

- Source: [trevorsixey-svg/nexus-earth-1.0](https://github.com/trevorsixey-svg/nexus-earth-1.0)
- Deployment history: [GitHub deployments](https://github.com/trevorsixey-svg/nexus-earth-1.0/deployments)
- Vercel project: [nexus-earth-1-0](https://vercel.com/mine-4c36/nexus-earth-1-0)

The deployment status check confirms that the latest preview build passed. Use the deployment history to open the current preview URL; a stable custom production domain has not yet been recorded here.

### FastAPI service entry points

| Project | Start command | Health endpoint |
|---|---|---|
| ORION AI | `uvicorn orion.api:app --host 0.0.0.0 --port $PORT` | `/health` |
| SENTINEL AI | `uvicorn sentinel_ai.api:app --host 0.0.0.0 --port $PORT` | `/health` |
| Autonomous Research Lab | `uvicorn research_lab.api:app --host 0.0.0.0 --port $PORT` | `/health` |

The API service must be deployed separately from the Next.js frontend. The frontend cannot use the Streamlit URL as its API base URL.

## 4. PHANTOM NETWORK — Koyeb + Vercel deployment

[PHANTOM NETWORK source repository](https://github.com/trevorsixey-svg/phantom-network) · [Deployment guide](https://github.com/trevorsixey-svg/phantom-network/blob/main/DEPLOYMENT.md)

The deployment target is prepared as a public read-only portfolio demo:

- **Backend:** Rust/Axum API on Koyeb Free, built from the repository-root multi-stage Dockerfile.
- **Frontend:** Next.js analyst console on Vercel, using the `console` root directory.
- **Security posture:** `PHANTOM_READ_ONLY=true`; incident mutations, lab regeneration and PCAP uploads are disabled for public visitors.
- **Networking:** backend binds to `0.0.0.0` and Koyeb's assigned `PORT`; CORS is restricted to the exact Vercel origin.
- **Status:** repository and CI are deployment-ready; live service URLs will be added after Koyeb health checks and the Vercel browser test pass.

Koyeb Free has one 512 MB / 0.1 vCPU web instance per organization and scales to zero after one hour without traffic. Current telemetry and incident state are in memory and reset when the service restarts or sleeps. This is a portfolio demonstration, not a production SOC.

Offline PCAP import remains available for local authorised analysis only; public uploads are disabled. Version 1 accepts classic PCAP 2.4 Ethernet captures, processes metadata only and does not retain packet payloads.

The next engineering milestones are SQLite persistence with an append-only incident audit trail, richer offline forensic correlation, additional explainable anomaly analytics and authenticated analyst operations.

## 5. ATLAS ROBOTICS — local simulation project

[ATLAS ROBOTICS source repository](https://github.com/trevorsixey-svg/atlas-robotics)

ATLAS ROBOTICS is currently a local simulation-first engineering project. It is not yet a public hosted application.

- **Simulation engine:** Python 3.11, PyBullet DIRECT, FastAPI and a custom differential-drive URDF.
- **Web console:** Next.js 15, React Three Fiber and Three.js in the `web` directory.
- **Local API:** `http://127.0.0.1:8000`; start with `python -m atlas_robotics.main` from the repository root.
- **Local frontend:** `http://localhost:3000`; run `npm install` and `npm run dev` from `web`.
- **Tests:** GitHub Actions validates Python lint/tests and the Next.js production build.
- **Deployment status:** no public API or Vercel URL has been configured. The API stores one simulation in process memory and is intended for local development at this stage.

The initial release contains PyBullet physics, A* grid navigation, 48-ray simulated LiDAR, two obstacle scenarios and an interactive 3D digital twin. It does not connect to physical robots. Before public hosting, the API needs a safe demo/session model, resource limits and appropriate isolation; before hardware use, it needs a separate hardware safety architecture and formal risk review.

## 6. Public-demo safety and persistence

The current APIs are portfolio demonstrations and do not provide authenticated user accounts. Before exposing the FastAPI services publicly:

- Add per-IP request rate limits and sensible request-size limits.
- Keep customer dataset uploads disabled unless the service is private and access-controlled.
- Keep SENTINEL mutations disabled on a public demo unless the write workflow is deliberately enabled and protected.
- Use synthetic or explicitly authorised demonstration data only.
- Decide whether SQLite data may be temporary. Free hosting filesystems can be ephemeral; ORION, SENTINEL and Research Lab use SQLite for some state. A service restart can therefore erase saved runs, uploaded datasets, cases or notes unless persistent storage is configured.
- Do not treat self-reported actor names in ORION governance as authenticated identities or production authorisation.

The portfolio preference remains to avoid paid infrastructure and unnecessary login systems. The Next.js frontends should be marked as deployment-pending until their API hosting, environment variables and public-demo safeguards are configured.

## 7. Verification checklist

- [x] Confirm the Streamlit public profile is accessible.
- [x] Discover all ten current application URLs from the profile.
- [x] Open every app in a fresh browser session without login cookies.
- [x] Confirm all ten apps return HTTP 200 without a Streamlit sign-in redirect.
- [x] Apply the GradeHelperAI-inspired UI system to all ten Streamlit applications.
- [x] Align native Streamlit widget colours and controls with the shared design system.
- [x] Repair sidebar caption, helper-text and primary-button contrast across all ten applications.
- [x] Verify sidebar caption colour/opacity, navigation labels and primary-button text in clean browser sessions.
- [x] Verify the embedded app frame, navigation rail, hero panel and product branding in all ten live dashboards.
- [x] Add NEXUS EARTH as flagship project eleven and document its Vercel preview deployment.
- [ ] Exercise at least one core workflow and one download in each app.
- [ ] Deploy the three Next.js frontends with their matching HTTPS API URLs.
- [ ] Verify frontend-to-API connectivity, refresh behaviour, exports and mobile layout.
- [ ] Update the profile README with the final public frontend URLs when available.
