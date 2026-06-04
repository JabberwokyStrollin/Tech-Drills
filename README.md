# ⚡ Tech Drills

A static, self-hosted flashcard app for technical interview prep. No server, no build step, no API keys. Drop it in a repo, enable GitHub Pages, and start drilling.

---

## What It Does

Tech Drills organizes technical topics into two study modes:

- **Overview** — a comprehensive reference document for each topic, rendered from Markdown. Every term is defined on first use, every abbreviation is expanded, and code examples are included throughout. Read this before drilling to build a mental model.
- **Flashcards** — a shuffled deck of questions covering everything in the overview. Cards range from foundational to Staff Engineer interview level. Track correct/incorrect answers, accuracy percentage, and streak across a session.

**Company + Role filter** — select a company and job title to highlight the topics most relevant to that interview. Filter config lives in `companies.json` and is fully editable without touching any app code.

Topics are loaded from individual JSON files in the `topics/` folder. Adding a new topic is as simple as dropping in a new JSON file and adding one line to `topics.json`.

---

## Repo Structure

```
Tech-Drills/
├── index.html          # The entire app — HTML, CSS, and JS
├── topics.json         # Manifest listing all topic IDs to load
├── companies.json      # Company + role filter configuration
├── topics/
│   ├── java.json
│   ├── python.json
│   ├── go.json
│   ├── kafka.json
│   ├── spark.json
│   ├── flink.json
│   ├── databricks.json
│   ├── big_o.json
│   ├── aws_architecture.json
│   ├── data_platforms.json
│   ├── terraform_iac.json
│   ├── cicd_devops.json
│   ├── api_gateway.json
│   ├── iam.json
│   ├── cloud_security.json
│   ├── distributed_systems.json
│   └── kubernetes_eks.json
└── README.md
```

---

## Running the App

### GitHub Pages (recommended)

1. Push the repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select `main` branch and `/ (root)` folder
4. Click **Save**
5. App is live at `https://<your-username>.github.io/Tech-Drills`

Changes pushed to `main` are reflected within a minute or two.

---

### Locally in VS Code (Live Server)

Live Server gives you a local HTTP server with auto-reload on file save — the closest thing to running GitHub Pages locally.

1. Open the `Tech-Drills` folder in VS Code
2. Install the **Live Server** extension by Ritwick Dey (search in the Extensions panel — `Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Right-click `index.html` in the Explorer panel
4. Select **Open with Live Server**
5. App opens at `http://127.0.0.1:5500`

The app reloads automatically whenever you save any file in the folder.

---

### Locally via Terminal (no extensions needed)

If you have Python installed:

```bash
cd /path/to/Tech-Drills
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

> **Note:** Do not open `index.html` directly in a browser (`file://` path). The app loads JSON files via `fetch()`, which browsers block on `file://` for security reasons. Always use a local HTTP server or GitHub Pages.

---

## Adding a New Topic

### 1. Generate the topic JSON

Start a fresh conversation in Claude and paste the following prompt with `[TOPIC LABEL]` and `[topic_id]` filled in:

```
Generate a Tech Drills content file for the topic: [TOPIC LABEL].

Output a single valid JSON object matching this schema exactly:
{
  "topic_id": "[topic_id]",
  "topic_label": "[Topic Label]",
  "topic_color": "[hex color]",
  "tags": ["tag1", "tag2"],
  "overview_md": "...(full markdown string)...",
  "cards": [
    { "id": 1, "q": "...", "a": "..." }
  ]
}

OVERVIEW RULES:
- Written in Markdown
- Define every term on first use with a plain-English explanation
- Expand every abbreviation on first use as ABBR (Full Name)
- Be comprehensive — cover the entire topic, do not skip basics
- Use as many sections (## headings) as needed
- Include code blocks (``` fenced) where they clarify meaning
- Use **bold** for key terms on first use

CARD RULES:
- Every concept in the overview must be covered by at least one card
- 40–60 cards for large topics; fewer only if the topic is genuinely smaller
- Questions should vary from foundational to Staff Engineer level
- Answers should be 2–4 sentences, concise but complete
- No duplicate questions; no trivial yes/no questions

TAGS — pick all that apply:
language, backend, data-engineering, streaming, devops, infrastructure,
security, algorithms, cloud, distributed-systems, containers, ml

Output only the raw JSON. No explanation, no markdown fences around the JSON.
```

### 2. Save the file

Save the output as `topics/<topic_id>.json`. Use underscores, not hyphens, in the filename (e.g. `system_design.json`).

### 3. Register the topic

Open `topics.json` and add the new `topic_id` to the array:

```json
["java", "python", "go", ..., "system_design"]
```

### 4. Push and done

The new topic pill will appear in the app automatically.

---

## Adding a New Company or Role

Open `companies.json` and add an entry. No changes to `index.html` are needed.

### Adding a new company

```json
[
  {
    "company": "Acme Corp",
    "roles": [
      {
        "title": "Staff Data Engineer",
        "tags": ["data-engineering", "streaming", "cloud", "language", "distributed-systems"]
      }
    ]
  }
]
```

### Adding a new role to an existing company

```json
{
  "company": "Kaseya",
  "roles": [
    {
      "title": "Staff Engineer",
      "tags": ["cloud", "data-engineering", "infrastructure", "security", "containers", "streaming", "backend", "language", "distributed-systems"]
    },
    {
      "title": "Principal Engineer",
      "tags": ["cloud", "distributed-systems", "infrastructure", "security", "backend", "data-engineering"]
    }
  ]
}
```

### Available tags

Tags in `companies.json` are matched against tags on each topic JSON. Use only tags that appear in your topic files:

| Tag | Topics it covers |
|---|---|
| `language` | Java, Python, Go |
| `backend` | Java, Python, Go, Distributed Systems |
| `data-engineering` | Kafka, Spark, Flink, Databricks, Data Platforms |
| `streaming` | Kafka, Spark, Flink |
| `devops` | CI/CD & DevOps, Terraform/IaC |
| `infrastructure` | Terraform/IaC, AWS Architecture, Kubernetes/EKS |
| `security` | IAM, Cloud Security |
| `algorithms` | Big-O |
| `cloud` | AWS Architecture, IAM, Cloud Security |
| `distributed-systems` | Distributed Systems, Kafka |
| `containers` | Kubernetes/EKS |
| `ml` | Databricks |

---

## Topic JSON Schema Reference

```json
{
  "topic_id": "java",
  "topic_label": "Java",
  "topic_color": "#f89820",
  "tags": ["backend", "language"],
  "overview_md": "## What is Java\n\n...",
  "cards": [
    {
      "id": 1,
      "q": "What is the difference between an abstract class and an interface?",
      "a": "An abstract class can have state, constructors, and partial implementation; a class can only extend one. An interface is a pure contract with no state by default; a class can implement many. Use abstract class for shared behavior, interface for capability contracts."
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `topic_id` | string | Unique identifier, matches filename (e.g. `java` → `java.json`) |
| `topic_label` | string | Display name shown in the UI |
| `topic_color` | string | Hex color for the topic pill and overview title |
| `tags` | string[] | Used by the company/role filter to match relevant topics |
| `overview_md` | string | Full Markdown reference document for the topic |
| `cards` | object[] | Array of flashcard objects with `id`, `q` (question), `a` (answer) |
