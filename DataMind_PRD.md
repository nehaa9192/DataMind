# DataMind — AI Data Intelligence Platform
## Product Requirements Document (PRD) v1.0
**For Claude Code | April 2026 | Status: Ready for Development**

---

## 1. What You Are Building

Build a full-stack web application called **DataMind**. Users upload a CSV or Excel file. Three AI agents run automatically to understand the data, generate business insights, and answer natural language questions in a chat interface.

**Tech stack:**
- Backend: Python 3.11, FastAPI, Anthropic Claude API
- Frontend: React 18, Vite, Tailwind CSS
- AI Model: `claude-sonnet-4-20250514` for all agents
- Deployment: Railway (backend), Vercel (frontend)

---

## 2. Complete File Structure

Create EXACTLY this structure. Do not add or remove files.

```
datamind/
├── backend/
│   ├── main.py                    # FastAPI app — all routes
│   ├── agents/
│   │   ├── __init__.py            # empty
│   │   ├── schema_agent.py        # Agent 1 — understands data
│   │   ├── insight_agent.py       # Agent 2 — generates insights
│   │   └── qa_agent.py            # Agent 3 — answers questions
│   ├── utils/
│   │   ├── __init__.py            # empty
│   │   └── data_loader.py         # CSV/Excel parser
│   ├── requirements.txt
│   ├── .env                       # ANTHROPIC_API_KEY (never commit)
│   └── .gitignore                 # must include .env and venv/
└── frontend/
    ├── src/
    │   ├── App.jsx                 # main app with routing
    │   ├── api.js                  # all API calls in one place
    │   ├── pages/
    │   │   ├── UploadPage.jsx
    │   │   ├── InsightsPage.jsx
    │   │   └── ChatPage.jsx
    │   └── components/
    │       └── Sidebar.jsx
    ├── .env                        # VITE_API_URL
    └── package.json
```

---

## 3. Backend — requirements.txt

```
fastapi==0.111.0
uvicorn==0.30.1
anthropic==0.28.0
pandas==2.2.2
openpyxl==3.1.4
python-multipart==0.0.9
python-dotenv==1.0.1
sqlalchemy==2.0.30
```

---

## 4. Environment Variables

**backend/.env**
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

**frontend/.env**
```
VITE_API_URL=http://localhost:8000
```

> CRITICAL: Both .env files must be in .gitignore. Never commit API keys.

---

## 5. backend/utils/data_loader.py

```python
import pandas as pd
import io

def load_dataframe(file_bytes: bytes, filename: str) -> pd.DataFrame:
    """Load CSV or Excel file into a DataFrame."""
    if filename.endswith(".csv"):
        return pd.read_csv(io.BytesIO(file_bytes))
    elif filename.endswith((".xlsx", ".xls")):
        return pd.read_excel(io.BytesIO(file_bytes))
    else:
        raise ValueError(f"Unsupported file type: {filename}")


def summarize_dataframe(df: pd.DataFrame) -> dict:
    """Create a rich summary that agents can reason about."""
    summary = {
        "shape": {"rows": len(df), "columns": len(df.columns)},
        "columns": [],
        "sample_rows": df.head(5).fillna("NULL").to_dict(orient="records"),
    }

    for col in df.columns:
        col_info = {
            "name": col,
            "dtype": str(df[col].dtype),
            "null_count": int(df[col].isnull().sum()),
            "null_percent": round(df[col].isnull().mean() * 100, 1),
            "unique_count": int(df[col].nunique()),
        }
        if pd.api.types.is_numeric_dtype(df[col]):
            col_info["stats"] = {
                "min": round(float(df[col].min()), 2),
                "max": round(float(df[col].max()), 2),
                "mean": round(float(df[col].mean()), 2),
                "std": round(float(df[col].std()), 2),
            }
        else:
            top = df[col].value_counts().head(5).to_dict()
            col_info["top_values"] = {str(k): int(v) for k, v in top.items()}

        summary["columns"].append(col_info)

    return summary
```

---

## 6. backend/agents/schema_agent.py

```python
import anthropic
import json
import os
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))


def run_schema_agent(data_summary: dict) -> dict:
    """
    Agent 1: Understands data structure and quality.
    Input:  data_summary dict from summarize_dataframe()
    Output: structured JSON with column meanings and quality scores
    """

    system_prompt = """You are a senior data analyst agent. Your job is to:
1. Understand what a dataset is about from column names and sample data
2. Identify the business meaning of each column in plain English
3. Flag data quality issues: null_percent > 5% = warning, > 20% = critical
4. Give the dataset a descriptive title

Respond with valid JSON only. No extra text, no markdown fences."""

    user_message = f"""Analyze this dataset and return this exact JSON structure:
{{
  "dataset_title": "descriptive name for this dataset",
  "dataset_description": "2-3 sentences about what this data represents",
  "columns": [
    {{
      "name": "column_name",
      "business_meaning": "what this column represents in plain English",
      "data_quality": "good | warning | critical",
      "quality_note": "brief note if warning/critical, otherwise null"
    }}
  ],
  "overall_quality_score": 85,
  "quality_summary": "one sentence summary of overall data health"
}}

Dataset summary:
{json.dumps(data_summary, indent=2)}"""

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=2000,
        messages=[{"role": "user", "content": user_message}],
        system=system_prompt,
    )

    raw = response.content[0].text.strip()
    if raw.startswith("```"):
        raw = raw.split("```")[1]
        if raw.startswith("json"):
            raw = raw[4:]
    return json.loads(raw.strip())
```

---

## 7. backend/agents/insight_agent.py

```python
import anthropic
import json
import os
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))


def run_insight_agent(data_summary: dict, schema_result: dict) -> dict:
    """
    Agent 2: Generates business insights from data patterns.
    Input:  data_summary + schema_result from Agent 1
    Output: structured JSON with insights and key metrics
    """

    system_prompt = """You are a business intelligence analyst agent.
Look at data statistics and generate actionable insights.
Think like a consultant — what would a CEO find most valuable?
Every insight description must cite at least one specific number from the data.
Generate exactly 4-5 insights and 3-4 key metrics.
Respond with valid JSON only. No extra text, no markdown fences."""

    user_message = f"""Generate key business insights from this dataset analysis.

Return this exact JSON structure:
{{
  "insights": [
    {{
      "type": "trend | anomaly | correlation | forecast | warning",
      "title": "short punchy title (max 8 words)",
      "description": "2-3 sentences with specific numbers from the data",
      "priority": "high | medium | low",
      "recommended_action": "one concrete next step"
    }}
  ],
  "key_metrics": [
    {{
      "label": "metric name",
      "value": "formatted string e.g. $4.2M or 84,210",
      "change": "delta string e.g. +12% vs avg"
    }}
  ]
}}

Dataset schema: {json.dumps(schema_result, indent=2)}
Dataset statistics: {json.dumps(data_summary, indent=2)}"""

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=2000,
        messages=[{"role": "user", "content": user_message}],
        system=system_prompt,
    )

    raw = response.content[0].text.strip()
    if raw.startswith("```"):
        raw = raw.split("```")[1]
        if raw.startswith("json"):
            raw = raw[4:]
    return json.loads(raw.strip())
```

---

## 8. backend/agents/qa_agent.py

```python
import anthropic
import json
import os
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))


def run_qa_agent(
    question: str,
    data_summary: dict,
    schema_result: dict,
    insight_result: dict,
    chat_history: list,
) -> str:
    """
    Agent 3: Answers natural language questions about the data.
    Input:  user question + full dataset context + conversation history
    Output: plain string answer (not JSON)
    """

    system_prompt = f"""You are a friendly data analyst assistant.
You have full knowledge of the user's uploaded dataset.
Answer questions conversationally but precisely.
Always cite specific numbers. If unsure, say so clearly.
Keep answers to 2-4 sentences unless more detail is clearly needed.

DATASET CONTEXT:
Schema: {json.dumps(schema_result, indent=2)}
Statistics: {json.dumps(data_summary, indent=2)}
Pre-computed insights: {json.dumps(insight_result, indent=2)}"""

    messages = chat_history + [{"role": "user", "content": question}]

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1000,
        system=system_prompt,
        messages=messages,
    )

    return response.content[0].text
```

---

## 9. backend/main.py

```python
from fastapi import FastAPI, UploadFile, File, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import uvicorn

from utils.data_loader import load_dataframe, summarize_dataframe
from agents.schema_agent import run_schema_agent
from agents.insight_agent import run_insight_agent
from agents.qa_agent import run_qa_agent

app = FastAPI(title="DataMind API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173", "https://your-app.vercel.app"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# In-memory session store (keyed by session_id)
sessions: dict = {}


class ChatRequest(BaseModel):
    session_id: str
    question: str


@app.get("/health")
def health():
    return {"status": "ok"}


@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    """
    1. Parse uploaded CSV/Excel
    2. Run Schema Agent
    3. Run Insight Agent
    4. Cache results in session
    5. Return everything to frontend
    """
    try:
        contents = await file.read()
        df = load_dataframe(contents, file.filename)
        summary = summarize_dataframe(df)

        print(f"[Schema Agent] Running on {file.filename}...")
        schema = run_schema_agent(summary)

        print("[Insight Agent] Running...")
        insights = run_insight_agent(summary, schema)

        session_id = file.filename.replace(" ", "_")
        sessions[session_id] = {
            "summary": summary,
            "schema": schema,
            "insights": insights,
            "chat_history": [],
        }

        return {
            "session_id": session_id,
            "schema": schema,
            "insights": insights,
            "rows": summary["shape"]["rows"],
            "columns": summary["shape"]["columns"],
        }

    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except Exception as e:
        raise HTTPException(status_code=500, detail=f"Agent error: {str(e)}")


@app.post("/chat")
def chat(req: ChatRequest):
    """Q&A Agent — conversational questions about the uploaded data."""
    if req.session_id not in sessions:
        raise HTTPException(
            status_code=404,
            detail="Session not found. Please upload a file first."
        )

    session = sessions[req.session_id]

    answer = run_qa_agent(
        question=req.question,
        data_summary=session["summary"],
        schema_result=session["schema"],
        insight_result=session["insights"],
        chat_history=session["chat_history"],
    )

    # Append to history for multi-turn context
    session["chat_history"].append({"role": "user", "content": req.question})
    session["chat_history"].append({"role": "assistant", "content": answer})

    return {"answer": answer}


@app.get("/session/{session_id}")
def get_session(session_id: str):
    if session_id not in sessions:
        raise HTTPException(status_code=404, detail="Session not found")
    s = sessions[session_id]
    return {"schema": s["schema"], "insights": s["insights"]}


if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

---

## 10. Frontend Setup Commands

Run these commands exactly:

```bash
cd datamind
npm create vite@latest frontend -- --template react
cd frontend
npm install react-router-dom axios
npm install -D tailwindcss @tailwindcss/vite
```

Configure Tailwind — add to `vite.config.js`:
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

Add to `src/index.css`:
```css
@import "tailwindcss";
```

---

## 11. frontend/src/api.js

```javascript
const BASE = import.meta.env.VITE_API_URL;

export async function uploadFile(file) {
  const form = new FormData();
  form.append("file", file);
  const res = await fetch(`${BASE}/upload`, { method: "POST", body: form });
  if (!res.ok) {
    const err = await res.json();
    throw new Error(err.detail || "Upload failed");
  }
  return res.json();
}

export async function sendChat(session_id, question) {
  const res = await fetch(`${BASE}/chat`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ session_id, question }),
  });
  if (!res.ok) {
    const err = await res.json();
    throw new Error(err.detail || "Chat failed");
  }
  return res.json();
}

export async function getSession(session_id) {
  const res = await fetch(`${BASE}/session/${session_id}`);
  if (!res.ok) throw new Error("Session not found");
  return res.json();
}
```

---

## 12. frontend/src/App.jsx

```jsx
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import { useState } from "react";
import Sidebar from "./components/Sidebar";
import UploadPage from "./pages/UploadPage";
import InsightsPage from "./pages/InsightsPage";
import ChatPage from "./pages/ChatPage";

export default function App() {
  const [session, setSession] = useState(null);
  // session shape: { session_id, schema, insights, rows, columns }

  return (
    <BrowserRouter>
      <div className="flex h-screen bg-stone-50 font-mono">
        <Sidebar hasSession={!!session} />
        <main className="flex-1 overflow-auto">
          <Routes>
            <Route path="/" element={<UploadPage onSuccess={setSession} />} />
            <Route
              path="/insights"
              element={session ? <InsightsPage session={session} /> : <Navigate to="/" />}
            />
            <Route
              path="/chat"
              element={session ? <ChatPage session={session} /> : <Navigate to="/" />}
            />
          </Routes>
        </main>
      </div>
    </BrowserRouter>
  );
}
```

---

## 13. frontend/src/components/Sidebar.jsx

```jsx
import { NavLink } from "react-router-dom";

const links = [
  { to: "/", label: "Data Sources", icon: "↑" },
  { to: "/insights", label: "AI Insights", icon: "~" },
  { to: "/chat", label: "Ask AI", icon: "?" },
];

export default function Sidebar({ hasSession }) {
  return (
    <aside className="w-52 bg-white border-r border-stone-200 flex flex-col py-4">
      <div className="px-4 mb-6">
        <span className="text-emerald-700 font-bold text-lg">Data</span>
        <span className="text-stone-800 font-bold text-lg">Mind</span>
      </div>
      <nav className="flex flex-col gap-1 px-2">
        {links.map(({ to, label, icon }) => (
          <NavLink
            key={to}
            to={to}
            className={({ isActive }) =>
              `flex items-center gap-2 px-3 py-2 rounded text-sm transition-colors ${
                isActive
                  ? "bg-emerald-50 text-emerald-800 font-medium"
                  : "text-stone-500 hover:bg-stone-100 hover:text-stone-800"
              } ${!hasSession && to !== "/" ? "opacity-40 pointer-events-none" : ""}`
            }
          >
            <span>{icon}</span>
            {label}
          </NavLink>
        ))}
      </nav>
    </aside>
  );
}
```

---

## 14. frontend/src/pages/UploadPage.jsx

```jsx
import { useState, useRef } from "react";
import { useNavigate } from "react-router-dom";
import { uploadFile } from "../api";

export default function UploadPage({ onSuccess }) {
  const [dragging, setDragging] = useState(false);
  const [file, setFile] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const inputRef = useRef();
  const navigate = useNavigate();

  const handleFile = (f) => {
    const allowed = [".csv", ".xlsx", ".xls"];
    const ext = "." + f.name.split(".").pop().toLowerCase();
    if (!allowed.includes(ext)) {
      setError("Please upload a CSV or Excel file (.csv, .xlsx, .xls)");
      return;
    }
    setFile(f);
    setError(null);
  };

  const handleDrop = (e) => {
    e.preventDefault();
    setDragging(false);
    if (e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]);
  };

  const handleAnalyze = async () => {
    if (!file) return;
    setLoading(true);
    setError(null);
    try {
      const result = await uploadFile(file);
      onSuccess(result);
      navigate("/insights");
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="p-8 max-w-2xl mx-auto">
      <h1 className="text-2xl font-bold text-stone-800 mb-1">Upload your data</h1>
      <p className="text-stone-500 text-sm mb-8">
        AI agents will automatically analyze it on upload.
      </p>

      {/* Drop zone */}
      <div
        onClick={() => inputRef.current.click()}
        onDragOver={(e) => { e.preventDefault(); setDragging(true); }}
        onDragLeave={() => setDragging(false)}
        onDrop={handleDrop}
        className={`border-2 border-dashed rounded-xl p-12 text-center cursor-pointer transition-colors ${
          dragging
            ? "border-emerald-400 bg-emerald-50"
            : "border-stone-300 bg-white hover:border-emerald-300"
        }`}
      >
        <input
          ref={inputRef}
          type="file"
          accept=".csv,.xlsx,.xls"
          className="hidden"
          onChange={(e) => e.target.files[0] && handleFile(e.target.files[0])}
        />
        <div className="text-4xl mb-3">↑</div>
        <p className="font-medium text-stone-700 mb-1">Drop your file here</p>
        <p className="text-stone-400 text-sm">or click to browse</p>
        <div className="flex gap-2 justify-center mt-4">
          {[".csv", ".xlsx", ".xls"].map((ext) => (
            <span key={ext} className="text-xs px-2 py-1 bg-stone-100 rounded text-stone-500">
              {ext}
            </span>
          ))}
        </div>
      </div>

      {/* Selected file */}
      {file && (
        <div className="mt-4 flex items-center gap-3 p-3 bg-white border border-stone-200 rounded-lg">
          <span className="text-xs bg-emerald-100 text-emerald-800 px-2 py-1 rounded font-medium">
            {file.name.split(".").pop().toUpperCase()}
          </span>
          <span className="text-sm flex-1 text-stone-700">{file.name}</span>
          <span className="text-xs text-stone-400">
            {(file.size / 1024).toFixed(0)} KB
          </span>
          <div className="w-2 h-2 bg-emerald-400 rounded-full" />
        </div>
      )}

      {/* Error */}
      {error && (
        <div className="mt-4 p-3 bg-red-50 border border-red-200 rounded-lg text-red-700 text-sm">
          {error}
        </div>
      )}

      {/* Analyze button */}
      <button
        onClick={handleAnalyze}
        disabled={!file || loading}
        className="mt-6 w-full py-3 bg-emerald-600 text-white rounded-lg font-medium text-sm hover:bg-emerald-700 disabled:opacity-40 disabled:cursor-not-allowed transition-colors"
      >
        {loading ? "Agents are analyzing your data..." : "Analyze with AI →"}
      </button>

      {/* DB connectors — coming soon */}
      <div className="mt-10">
        <p className="text-xs text-stone-400 uppercase tracking-widest mb-3">
          Or connect a database
        </p>
        <div className="grid grid-cols-3 gap-3">
          {["PostgreSQL", "MySQL", "BigQuery"].map((db) => (
            <div
              key={db}
              className="p-4 bg-white border border-stone-200 rounded-lg text-center opacity-50"
            >
              <p className="text-xs font-medium text-stone-600">{db}</p>
              <span className="text-xs text-stone-400">Coming soon</span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

---

## 15. frontend/src/pages/InsightsPage.jsx

```jsx
import { useNavigate } from "react-router-dom";

const qualityColor = {
  good: "bg-emerald-100 text-emerald-800",
  warning: "bg-amber-100 text-amber-800",
  critical: "bg-red-100 text-red-800",
};

const insightColor = {
  trend: "bg-blue-100 text-blue-800",
  anomaly: "bg-red-100 text-red-800",
  correlation: "bg-emerald-100 text-emerald-800",
  forecast: "bg-amber-100 text-amber-800",
  warning: "bg-orange-100 text-orange-800",
};

const priorityColor = {
  high: "text-red-600",
  medium: "text-amber-600",
  low: "text-stone-400",
};

export default function InsightsPage({ session }) {
  const navigate = useNavigate();
  const { schema, insights, rows, columns } = session;

  return (
    <div className="p-8 max-w-4xl mx-auto">
      <div className="flex items-center justify-between mb-6">
        <div>
          <h1 className="text-2xl font-bold text-stone-800">
            {schema.dataset_title}
          </h1>
          <p className="text-stone-500 text-sm mt-1">{schema.dataset_description}</p>
        </div>
        <button
          onClick={() => navigate("/chat")}
          className="px-4 py-2 bg-emerald-600 text-white rounded-lg text-sm hover:bg-emerald-700 transition-colors"
        >
          Ask a question →
        </button>
      </div>

      {/* Key metrics */}
      <div className="grid grid-cols-2 md:grid-cols-4 gap-3 mb-8">
        <div className="bg-stone-100 rounded-lg p-4">
          <p className="text-xs text-stone-500 uppercase tracking-wide mb-1">Rows</p>
          <p className="text-2xl font-bold text-stone-800">{rows?.toLocaleString()}</p>
        </div>
        <div className="bg-stone-100 rounded-lg p-4">
          <p className="text-xs text-stone-500 uppercase tracking-wide mb-1">Columns</p>
          <p className="text-2xl font-bold text-stone-800">{columns}</p>
        </div>
        {insights.key_metrics?.slice(0, 2).map((m) => (
          <div key={m.label} className="bg-stone-100 rounded-lg p-4">
            <p className="text-xs text-stone-500 uppercase tracking-wide mb-1">{m.label}</p>
            <p className="text-2xl font-bold text-stone-800">{m.value}</p>
            {m.change && <p className="text-xs text-emerald-600 mt-1">{m.change}</p>}
          </div>
        ))}
      </div>

      {/* AI Insights */}
      <h2 className="text-sm font-medium text-stone-400 uppercase tracking-widest mb-3">
        AI Insights
      </h2>
      <div className="flex flex-col gap-3 mb-8">
        {insights.insights?.map((insight, i) => (
          <div key={i} className="bg-white border border-stone-200 rounded-xl p-4">
            <div className="flex items-start gap-3">
              <span className={`text-xs px-2 py-1 rounded-full font-medium ${insightColor[insight.type] || "bg-stone-100 text-stone-600"}`}>
                {insight.type}
              </span>
              <div className="flex-1">
                <p className="font-medium text-stone-800 text-sm">{insight.title}</p>
                <p className="text-stone-500 text-sm mt-1 leading-relaxed">{insight.description}</p>
                {insight.recommended_action && (
                  <p className="text-xs mt-2 text-stone-400">
                    Action: <span className="text-stone-600">{insight.recommended_action}</span>
                  </p>
                )}
              </div>
              <span className={`text-xs font-medium ${priorityColor[insight.priority]}`}>
                {insight.priority}
              </span>
            </div>
          </div>
        ))}
      </div>

      {/* Schema table */}
      <h2 className="text-sm font-medium text-stone-400 uppercase tracking-widest mb-3">
        Column Schema
      </h2>
      <div className="bg-white border border-stone-200 rounded-xl overflow-hidden">
        <table className="w-full text-sm">
          <thead className="bg-stone-50 border-b border-stone-200">
            <tr>
              <th className="text-left p-3 text-xs text-stone-500 font-medium">Column</th>
              <th className="text-left p-3 text-xs text-stone-500 font-medium">Meaning</th>
              <th className="text-left p-3 text-xs text-stone-500 font-medium">Quality</th>
            </tr>
          </thead>
          <tbody>
            {schema.columns?.map((col, i) => (
              <tr key={i} className="border-b border-stone-100 last:border-0">
                <td className="p-3 font-mono text-xs text-stone-700">{col.name}</td>
                <td className="p-3 text-stone-600 text-xs">{col.business_meaning}</td>
                <td className="p-3">
                  <span className={`text-xs px-2 py-0.5 rounded-full ${qualityColor[col.data_quality]}`}>
                    {col.data_quality}
                  </span>
                  {col.quality_note && (
                    <p className="text-xs text-stone-400 mt-1">{col.quality_note}</p>
                  )}
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}
```

---

## 16. frontend/src/pages/ChatPage.jsx

```jsx
import { useState, useRef, useEffect } from "react";
import { sendChat } from "../api";

const SUGGESTED = [
  "What are the top categories?",
  "Any data quality issues?",
  "What is the main trend?",
  "Summarize this dataset.",
];

export default function ChatPage({ session }) {
  const [messages, setMessages] = useState([
    {
      role: "ai",
      text: `Hello! I've analyzed your data — ${session.rows?.toLocaleString()} rows across ${session.columns} columns. What would you like to know?`,
    },
  ]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const bottomRef = useRef();

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  const send = async (question) => {
    if (!question.trim() || loading) return;
    const q = question.trim();
    setInput("");
    setMessages((prev) => [...prev, { role: "user", text: q }]);
    setLoading(true);

    try {
      const { answer } = await sendChat(session.session_id, q);
      setMessages((prev) => [...prev, { role: "ai", text: answer }]);
    } catch (err) {
      setMessages((prev) => [
        ...prev,
        { role: "ai", text: `Sorry, I hit an error: ${err.message}` },
      ]);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="flex flex-col h-full">
      {/* Messages */}
      <div className="flex-1 overflow-y-auto p-6 flex flex-col gap-4">
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`flex ${msg.role === "user" ? "justify-end" : "justify-start"}`}
          >
            <div
              className={`max-w-lg px-4 py-3 rounded-xl text-sm leading-relaxed ${
                msg.role === "user"
                  ? "bg-emerald-600 text-white"
                  : "bg-white border border-stone-200 text-stone-800"
              }`}
            >
              {msg.text}
            </div>
          </div>
        ))}

        {/* Suggested chips — shown after first message only */}
        {messages.length === 1 && (
          <div className="flex gap-2 flex-wrap">
            {SUGGESTED.map((q) => (
              <button
                key={q}
                onClick={() => send(q)}
                className="text-xs px-3 py-2 bg-white border border-stone-200 rounded-full text-stone-600 hover:border-emerald-400 hover:text-emerald-700 transition-colors"
              >
                {q}
              </button>
            ))}
          </div>
        )}

        {/* Typing indicator */}
        {loading && (
          <div className="flex justify-start">
            <div className="bg-white border border-stone-200 rounded-xl px-4 py-3">
              <div className="flex gap-1">
                {[0, 1, 2].map((i) => (
                  <div
                    key={i}
                    className="w-2 h-2 bg-stone-400 rounded-full animate-bounce"
                    style={{ animationDelay: `${i * 0.15}s` }}
                  />
                ))}
              </div>
            </div>
          </div>
        )}
        <div ref={bottomRef} />
      </div>

      {/* Input bar */}
      <div className="border-t border-stone-200 bg-white p-4 flex gap-3">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && send(input)}
          placeholder="Ask anything about your data..."
          className="flex-1 bg-stone-100 rounded-lg px-4 py-2.5 text-sm text-stone-800 outline-none focus:ring-2 focus:ring-emerald-400"
        />
        <button
          onClick={() => send(input)}
          disabled={!input.trim() || loading}
          className="px-4 py-2.5 bg-emerald-600 text-white rounded-lg text-sm hover:bg-emerald-700 disabled:opacity-40 disabled:cursor-not-allowed transition-colors"
        >
          Send
        </button>
      </div>
    </div>
  );
}
```

---

## 17. backend/.gitignore

```
venv/
.env
__pycache__/
*.pyc
.DS_Store
```

---

## 18. How to Run Locally

**Backend:**
```bash
cd datamind/backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux
pip install -r requirements.txt
python main.py
# → running at http://localhost:8000
# → test UI at http://localhost:8000/docs
```

**Frontend:**
```bash
cd datamind/frontend
npm install
npm run dev
# → running at http://localhost:5173
```

---

## 19. Deployment

**Backend → Railway:**
1. Push `backend/` to GitHub
2. New project at railway.app → connect repo
3. Add env var: `ANTHROPIC_API_KEY`
4. Copy the Railway URL, update `allow_origins` in `main.py`

**Frontend → Vercel:**
1. Push `frontend/` to GitHub
2. Connect at vercel.com
3. Add env var: `VITE_API_URL` = your Railway URL
4. Deploy

---

## 20. Acceptance Criteria — Build is Done When ALL Pass

- [ ] POST `/upload` with a CSV returns `schema` and `insights` JSON within 30s
- [ ] Schema Agent flags columns where `null_percent > 5%` as `warning`
- [ ] Insight Agent returns exactly 4-5 insights and 3-4 key metrics
- [ ] Q&A Agent maintains context across 3+ conversation turns (test by referring to a previous answer)
- [ ] Uploading a `.pdf` returns HTTP 400 with a clear error message
- [ ] Frontend Upload page drag-and-drop works in Chrome
- [ ] Insights page shows all columns and all insight cards
- [ ] Chat page sends a message and receives a reply with specific data references
- [ ] App is accessible via a public HTTPS URL
- [ ] No API keys appear anywhere in the git repository

---

*DataMind PRD v1.0 — End of Document*
*Paste this entire file into Claude Code and say: "Build this project exactly as specified."*
