# CreatorIQ — reviewer deployment guide

## Recommended demonstration hosting: Streamlit Community Cloud

This deploys the existing Streamlit app as an evidence-first demonstration. Creator profile data is a dated public-directory snapshot, not a live official platform feed. Email is **simulation only**, and social messages are **manual-ready only**.

### Preflight

1. Use a public or authorized GitHub repository with `app.py`, `requirements.txt`, `src/`, `data/`, and this guide at the repository root. Do **not** commit real `.env` or `.streamlit/secrets.toml` files.
2. Run `python -m pip install -r requirements.txt` in a Python virtual environment, then `python -m pytest -q`.
3. Optional local UI check: `python -m streamlit run app.py`.

### Deploy

1. Open https://share.streamlit.io/ and sign in with GitHub.
2. Choose **Create app** > **Yup, I have an app**.
3. Set GitHub repository to `aman07052005/CreatorIQ-Edxso-AI-Engineer-Assignment-1`, branch to `main`, and file path to `app.py`.
4. Under **Advanced settings**, use a supported Python version (for example 3.12) and add this Streamlit secret:

```toml
CREATORIQ_PUBLIC_DEMO = "true"
```

This is a **non-secret mode flag**. Do not add an API key unless you intend to use optional LLM personalization. The default application works without model credentials.
5. Deploy, then open the generated `*.streamlit.app` link in a private/incognito browser window to test the reviewer experience.

### Required smoke test

- Overview renders totals, distribution and source-quality notice.
- Discover & qualify lists creators and filters correctly.
- Outreach studio generates personalized email and social drafts for PASS-qualified creators.
- Log an email simulation for an eligible creator: it should display success, and **no email is sent**.
- Repeat the same simulation in the same session: it should show **duplicate prevented**.
- Activity tracker shows the logged simulated action and allows a CSV download.
- Use a separate private-browser session: it should start with an independent outreach log.

### Persistence and live-data limitations

`CREATORIQ_PUBLIC_DEMO=true` creates one SQLite log per browser session in temporary server storage so reviewer actions do not interfere with each other. This mode **does not guarantee durable logs** across browser sessions or server restarts. Streamlit Community Cloud does not guarantee persistence of local file storage. A production deployment would require a persistent database and authentication. If durable cross-session history is a strict evaluation requirement, do **not** represent this public demo as satisfying that requirement; switch to a persistent database before submitting.

The original app without this flag uses its existing local SQLite database (`data/outreach.db`), preserving its previous local behavior.

### Final handoff to HR

Share the actual deployed Streamlit URL (not just the GitHub URL), the GitHub repository, and the demo video from the README. Include the qualifications that sources are directory snapshots and outreach is simulated.

Official deployment guide: https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy
Official storage guidance: https://docs.streamlit.io/develop/concepts/connections/connecting-to-data
