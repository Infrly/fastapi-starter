# FastAPI starter for Infrly

A minimal [FastAPI](https://fastapi.tiangolo.com/) app with a health check and an optional PostgreSQL connection. It deploys on [Infrly](https://getinfrly.com/?utm_source=github&utm_medium=listing&utm_campaign=template_fastapi_starter) the first time, with no Dockerfile and no configuration.

[![Deploy to Infrly](https://getinfrly.com/deploy-button.svg)](https://app.getinfrly.com/deploy?repo=https://github.com/Infrly/fastapi-starter)

## Deploy on Infrly

**Quickest:** click **Deploy to Infrly** above, sign in with GitHub and press **Deploy**. Or choose **Deploy a template** on the Infrly dashboard. Infrly is free during its public beta.

**From your own copy:** click **Use this template** on GitHub to copy the repository into your account, then in Infrly choose **New service → Web Service** and pick your copy. Infrly fills in these settings for you:

| Setting | Value |
|---|---|
| Runtime | Python |
| Install command | `pip install -r requirements.txt` |
| Start command | `uvicorn main:app --host 0.0.0.0 --port $PORT` |
| Health check path | `/health` |

Every push to your branch deploys the new version.

## Add a database

In the same Infrly project, create a **PostgreSQL** service. Copy its internal connection URL into this service's environment variables as `DATABASE_URL` and redeploy. The home page then shows the connection.

## Run it locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Then edit `main.py`.

## Learn more

- [Infrly documentation](https://docs.getinfrly.com/getting-started.html)
- [Infrly](https://getinfrly.com/?utm_source=github&utm_medium=listing&utm_campaign=template_fastapi_starter): deploy web apps, static sites, cron jobs and databases from GitHub

MIT licensed.
