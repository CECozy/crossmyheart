# crossmyheart
Below is a complete, single-paste starter repo. Create a new GitHub repository, then add these files with the exact paths and contents. After committing, follow the deploy steps in README.md.

PATH: README.md

Truthful News MVP (Free-tier Starter)

A minimal, free-tier-friendly MVP for aggregating credible news, clustering related claims, and showing transparent, citation-linked summaries.

What’s included
• Next.js frontend (Vercel free tier)
• FastAPI API (Render free tier)
• Neon Postgres with pgvector (free tier)
• Worker for RSS ingestion, sentence extraction, embeddings, clustering, and extractive summaries (GitHub Actions cron)
• Open-source embeddings (MiniLM-384)

Quick start
1) Create a Neon Postgres project and copy its DATABASEURL.
2) In Neon’s SQL editor, run infra/schema.sql.
3) Deploy apps/api to Render (set env: DATABASEURL).
4) Import apps/web to Vercel (set env: NEXTPUBLICAPIURL to your API base URL).
5) Set GitHub repo secrets (DATABASEURL) for the cron workflow.
6) Wait ~15–30 minutes for ingestion; summaries should appear.

Notes
• Limit feeds to ~20 for free tiers.
• Summaries are simple and extractive to keep costs at £0.
• Upgrade models and infra as you grow.

PATH: infra/schema.sql

-- Enable pgvector
CREATE EXTENSION IF NOT EXISTS vector;

-- Sources
CREATE TABLE IF NOT EXISTS sources (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  url TEXT NOT NULL UNIQUE,
  feedurl TEXT,
  reliabilityscore REAL DEFAULT 0.7,
  createdat TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Articles
CREATE TABLE IF NOT EXISTS articles (
  id BIGSERIAL PRIMARY KEY,
  sourceid INT REFERENCES sources(id),
  url TEXT UNIQUE NOT NULL,
  title TEXT,
  publishedat TIMESTAMP WITH TIME ZONE,
  text TEXT,
  lang TEXT DEFAULT 'en',
  createdat TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Claims (key sentences)
CREATE TABLE IF NOT EXISTS claims (
  id BIGSERIAL PRIMARY KEY,
  articleid BIGINT REFERENCES articles(id) ON DELETE CASCADE,
  sentence TEXT NOT NULL,
  embedding vector(384)
);

-- Clusters
CREATE TABLE IF NOT EXISTS claimclusters (
  id BIGSERIAL PRIMARY KEY,
  centroid vector(384),
  label TEXT,
  createdat TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE IF NOT EXISTS claimmembership (
  claimid BIGINT REFERENCES claims(id) ON DELETE CASCADE,
  clusterid BIGINT REFERENCES claimclusters(id) ON DELETE CASCADE,
  stance TEXT DEFAULT 'unknown',
  PRIMARY KEY (claimid, clusterid)
);

-- Summaries
CREATE TABLE IF NOT EXISTS summaries (
  id BIGSERIAL PRIMARY KEY,
  clusterid BIGINT REFERENCES claimclusters(id) ON DELETE CASCADE,
  summarytext TEXT NOT NULL,
  confidence REAL DEFAULT 0.5,
  createdat TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idxarticlespublishedat ON articles(publishedat DESC);

PATH: apps/api/requirements.txt

fastapi==0.110.0
uvicorn[standard]==0.29.0
asyncpg==0.29.0
pydantic==2.6.4
python-dotenv==1.0.1

PATH: apps/api/main.py

import os
import asyncpg
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List

DATABASEURL = os.environ.get("DATABASEURL")

app = FastAPI(title="Truthful News API", version="0.1")

CORS (loose for MVP; tighten to your domain later)
app.addmiddleware(
    CORSMiddleware,
    alloworigins=[""],
    allowcredentials=True,
    allowmethods=[""],
    allowheaders=[""],
)

async def getconn():
    if not DATABASEURL:
        raise RuntimeError("DATABASEURL not set")
    return await asyncpg.connect(DATABASEURL)

class Summary(BaseModel):
    clusterid: int
    summarytext: str
    confidence: float

@app.get("/healthz")
async def healthz():
    return {"ok": True}

@app.get("/summaries", responsemodel=List[Summary])
async def listsummaries(limit: int = 20):
    try:
        conn = await getconn()
        rows = await conn.fetch("""
          SELECT s.clusterid, s.summarytext, s.confidence
          FROM summaries s
          ORDER BY s.createdat DESC
          LIMIT $1
        """, limit)
        await conn.close()
        return [Summary(dict(r)) for r in rows]
    except Exception as e:
        raise HTTPException(statuscode=500, detail=str(e))

@app.get("/clusters/{clusterid}")
async def getcluster(clusterid: int):
    conn = await getconn()
    cluster = await conn.fetchrow("SELECT id, label FROM claimclusters WHERE id=$1", clusterid)
    if not cluster:
        await conn.close()
        raise HTTPException(404, "not found")
    claims = await conn.fetch("""
      SELECT c.id, c.sentence, a.title, a.url, a.publishedat
      FROM claims c
      JOIN claimmembership m ON m.claimid=c.id
      JOIN articles a ON a.id=c.articleid
      WHERE m.clusterid=$1
      ORDER BY a.publishedat DESC NULLS LAST
    """, clusterid)
    await conn.close()
    return {"cluster": dict(cluster), "claims": [dict(r) for r in claims]}

PATH: apps/web/package.json

{
  "name": "truthful-news-web",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000"
  },
  "dependencies": {
    "next": "14.1.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  }
}

PATH: apps/web/next.config.js

/ @type {import('next').NextConfig} /
const nextConfig = {
  reactStrictMode: true
};
module.exports = nextConfig;

PATH: apps/web/pages/index.tsx

import { useEffect, useState } from "react";

type Summary = { clusterid: number; summarytext: string; confidence: number };

export default function Home() {
  const [items, setItems] = useState<Summary[]>([]);
  const API = process.env.NEXTPUBLICAPIURL as string;

  useEffect(() => {
    if (!API) return;
    fetch(${API}/summaries)
      .then(r => r.json())
      .then(setItems)
      .catch(console.error);
  }, [API]);

  return (
    <main style={{maxWidth: "720px", margin: "2rem auto", padding: "1rem"}}>
      <h1 style={{fontSize: "1.6rem", fontWeight: 700}}>Today’s Evidence-Based Brief</h1>
      <p style={{color:"#666"}}>Neutral summaries with source links and confidence.</p>
      <ul style={{listStyle:"none", padding:0, marginTop:"1rem"}}>
        {items.map(it => (
          <li key={it.clusterid} style={{border:"1px solid #ddd", borderRadius:8, padding:"1rem", marginBottom:"1rem"}}>
            <div style={{fontSize:12, color:"#555"}}>Confidence: {(it.confidence100).toFixed(0)}%</div>
            <p style={{marginTop:8, lineHeight:1.5}}>{it.summarytext}</p>
            <a href={/story/${it.clusterid}} style={{color:"#3b82f6", textDecoration:"underline"}}>Open story →</a>
          </li>
        ))}
      </ul>
    </main>
  );
}

PATH: apps/web/pages/story/[id].tsx

import { useRouter } from "next/router";
import { useEffect, useState } from "react";

export default function Story() {
  const router = useRouter();
  const { id } = router.query;
  const API = process.env.NEXTPUBLICAPIURL as string;
  const [data, setData] = useState<any>(null);

  useEffect(() => {
    if (!id || !API) return;
    fetch(${API}/clusters/${id})
      .then(r => r.json())
      .then(setData)
      .catch(console.error);
  }, [id, API]);

  if (!data) return <div style={{padding:"1rem"}}>Loading...</div>;

  return (
    <main style={{maxWidth: "720px", margin: "2rem auto", padding: "1rem"}}>
      <h1 style={{fontSize:"1.6rem", fontWeight:700}}>{data.cluster.label || "Story"}</h1>
      <h2 style={{fontSize:"1rem", color:"#666", marginTop:4, marginBottom:16}}>Evidence and sources</h2>
      <ul style={{listStyle:"none", padding:0}}>
        {data.claims.map((c: any) => (
          <li key={c.id} style={{border:"1px solid #ddd", borderRadius:8, padding:"0.75rem", marginBottom:"0.75rem"}}>
            <p style={{marginBottom:6}}>{c.sentence}</p>
            <a href={c.url} target="blank" rel="noreferrer" style={{fontSize:12, color:"#3b82f6", textDecoration:"underline"}}>
              Source: {c.title}
            </a>
          </li>
        ))}
      </ul>
    </main>
  );
}

PATH: apps/web/tsconfig.json

{
  "compilerOptions": {
    "target": "ES2019",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": false,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true
  },
  "include": ["next-env.d.ts", "/.ts", "/.tsx"],
  "exclude": ["nodemodules"]
}

PATH: apps/web/package-lock.json

{}

PATH: apps/worker/requirements.txt

asyncpg==0.29.0
feedparser==6.0.11
beautifulsoup4==4.12.3
html5lib==1.1
requests==2.31.0
sentence-transformers==2.6.1

PATH: apps/worker/seedsources.json

[
  {"name": "Reuters Top News", "url": "https://www.reuters.com", "feedurl": "https://feeds.reuters.com/reuters/UKTopNews"},
  {"name": "AP Top Stories", "url": "https://apnews.com", "feedurl": "https://apnews.com/apf-topnews"},
  {"name": "BBC UK", "url": "https://www.bbc.co.uk", "feedurl": "http://feeds.bbci.co.uk/news/rss.xml"},
  {"name": "Gov.UK Press Office", "url": "https://www.gov.uk", "feedurl": "https://www.gov.uk/government/announcements.atom"}
]

PATH: apps/worker/main.py

import os, json, re, html
import asyncpg, feedparser, requests
from datetime import datetime, timezone
from bs4 import BeautifulSoup
from sentencetransformers import SentenceTransformer
import numpy as np

DATABASEURL = os.environ.get("DATABASEURL")
MODELNAME = os.environ.get("EMBEDMODEL", "sentence-transformers/paraphrase-MiniLM-L6-v2")  # 384-dim

model = SentenceTransformer(MODELNAME)

def cleantext(htmltext: str) -> str:
    if not htmltext:
        return ""
    soup = BeautifulSoup(htmltext, "html.parser")
    for s in soup(["script", "style", "noscript"]):
        s.decompose()
    text = soup.gettext("\n")
    text = re.sub(r"\n{2,}", "\n", text)
    return html.unescape(text).strip()

def fetchfulltext(url: str) -> str:
    try:
        r = requests.get(url, timeout=10, headers={"User-Agent": "truthful-news-mvp/0.1"})
        if r.statuscode != 200:
            return ""
        return cleantext(r.text)
    except Exception:
        return ""

def keysentences(text: str, maxsentences=5):
    # naive sentence splitter; keep mid-length sentences
    sents = re.split(r'(?<=[.!?])\s+', text)
    sents = [s.strip() for s in sents if 40 <= len(s) <= 260]
    return sents[:maxsentences]

async def upsertsource(conn, name, url, feedurl):
    row = await conn.fetchrow("""
      INSERT INTO sources (name, url, feedurl)
      VALUES ($1,$2,$3)
      ON CONFLICT (url) DO UPDATE SET feedurl=EXCLUDED.feedurl
      RETURNING id
    """, name, url, feedurl)
    return row["id"]

async def upsertarticle(conn, sourceid, url, title, publishedat, text):
    row = await conn.fetchrow("""
      INSERT INTO articles (sourceid, url, title, publishedat, text)
      VALUES ($1,$2,$3,$4,$5)
      ON CONFLICT (url) DO NOTHING
      RETURNING id
    """, sourceid, url, title, publishedat, text)
    return row["id"] if row else None

async def ensurecluster(conn, embvec):
    row = await conn.fetchrow("""
      SELECT id, 1 - (centroid <=> $1::vector) AS sim
      FROM claimclusters
      ORDER BY centroid <=> $1::vector ASC
      LIMIT 1
    """, embvec)
    if row and row["sim"] and row["sim"] > 0.80:
        return row["id"]
    newid = await conn.fetchval("INSERT INTO claimclusters (centroid) VALUES ($1) RETURNING id", embvec)
    return newid

async def addclaim(conn, articleid, sentence, embvec, clusterid):
    cid = await conn.fetchval("""
      INSERT INTO claims (articleid, sentence, embedding)
      VALUES ($1,$2,$3) RETURNING id
    """, articleid, sentence, embvec)
    await conn.execute("""
      INSERT INTO claimmembership (claimid, clusterid, stance)
      VALUES ($1,$2,'unknown')
      ON CONFLICT DO NOTHING
    """, cid, clusterid)

async def summarizecluster(conn, clusterid):
    rows = await conn.fetch("""
      SELECT c.sentence, a.title
      FROM claims c
      JOIN claimmembership m ON m.claimid=c.id
      JOIN articles a ON a.id=c.articleid
      WHERE m.clusterid=$1
      ORDER BY a.publishedat DESC NULLS LAST
      LIMIT 6
    """, clusterid)
    if not rows:
        return
    # basic extractive: take up to 3 distinct sentences
    sentences = []
    seen = set()
    for r in rows:
        s = r["sentence"]
        if s not in seen:
            sentences.append(s)
            seen.add(s)
        if len(sentences) >= 3:
            break
    summary = " ".join(sentences)
    # confidence = unique source count capped at 4, scaled to [0.25, 1.0]
    srccount = await conn.fetchval("""
      SELECT COUNT(DISTINCT a.sourceid)
      FROM claims c
      JOIN claimmembership m ON m.claimid=c.id
      JOIN articles a ON a.id=c.articleid
      WHERE m.clusterid=$1
    """, clusterid)
    conf = max(0.25, min(1.0, (srccount or 1) / 4.0))
    await conn.execute("""
      INSERT INTO summaries (clusterid, summarytext, confidence)
      VALUES ($1,$2,$3)
      ON CONFLICT DO NOTHING
    """, clusterid, summary, conf)

async def run():
    if not DATABASEURL:
        raise RuntimeError("DATABASEURL not set")
    conn = await asyncpg.connect(DATABASEURL)

    # Seed sources
    seedpath = os.path.join(os.path.dirname(file), "seedsources.json")
    with open(seedpath, "r") as f:
        seeds = json.load(f)

    for s in seeds:
        srcid = await upsertsource(conn, s["name"], s["url"], s["feedurl"])
        feed = feedparser.parse(s["feedurl"])
        for entry in feed.entries[:30]:
            url = getattr(entry, "link", None)
            title = getattr(entry, "title", None)
            published = None
            if getattr(entry, "publishedparsed", None):
                published = datetime(entry.publishedparsed[:6], tzinfo=timezone.utc)
            if not url:
                continue
            # Try to get full text; fallback to summary/detail
            texthtml = getattr(entry, "summary", "") or getattr(entry, "description", "")
            fulltext = fetchfulltext(url) or cleantext(texthtml)
            artid = await upsertarticle(conn, srcid, url, title, published, fulltext)
            if not artid or not fulltext:
                continue

            sentences = keysentences(fulltext, maxsentences=5)
            if not sentences:
                continue
            embs = model.encode(sentences, normalizeembeddings=True)
            for sent, emb in zip(sentences, embs):
                # pgvector wants python list, cast to list of floats
                emblist = emb.astype(np.float32).tolist()
                clusterid = await ensurecluster(conn, emblist)
                await addclaim(conn, artid, sent, emblist, clusterid)
                # Create a summary if none exists for this cluster yet
                hassum = await conn.fetchval("SELECT 1 FROM summaries WHERE clusterid=$1 LIMIT 1", clusterid)
                if not hassum:
                    await summarizecluster(conn, clusterid)

    await conn.close()

if name == "main":
    import asyncio
    asyncio.run(run())

PATH: .github/workflows/cron.yml

name: ingest-cron

on:
  schedule:
    - cron: "/15    *"
  workflowdispatch:

jobs:
  ingest:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - name: Install worker deps
        run: |
          python -m pip install --upgrade pip
          pip install -r apps/worker/requirements.txt
      - name: Run ingestion
        env:
          DATABASEURL: ${{ secrets.DATABASEURL }}
          EMBEDMODEL: sentence-transformers/paraphrase-MiniLM-L6-v2
        run: python apps/worker/main.py

PATH: apps/api/Procfile

web: uvicorn main:app --host 0.0.0.0 --port $PORT

PATH: apps/api/render.yaml

services:
  - type: web
    name: truthful-news-api
    env: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn main:app --host 0.0.0.0 --port $PORT
    rootDir: apps/api
    envVars:
      - key: DATABASEURL
        sync: false

PATH: apps/web/vercel.json

{
