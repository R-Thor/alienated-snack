# 📘 Living Documentation  
**Codename:** alienated‑sack

## 🧭 Overview
**Living Documentation** is a system that keeps documentation continuously aligned with the actual state of a codebase. Instead of relying on manual updates or static files that drift over time, Living Documentation uses automation, deterministic scripts, and AI‑readable structures to ensure that documentation is always accurate, always current, and always trustworthy.

This project defines the architecture, tooling, and workflows required to implement Living Documentation in any repository.

---

## 🌱 Core Principles

### **1. Documentation is a first‑class artifact**
It evolves alongside the code, not after it.

### **2. Documentation must be machine‑readable**
AI agents, CI systems, and automation pipelines must be able to parse and validate it.

### **3. Documentation must be deterministic**
No ambiguity, no guessing, no drift.  
If the repo changes, the documentation updates.

### **4. Documentation must be version‑aware**
Every piece of documentation corresponds to a specific commit, branch, or tag.

---

## 🧱 Architecture

### **Layer 1 — Structural Inventory (`file.index`)**
A canonical, deterministic list of all files in the repository.

- Generated automatically  
- Sorted byte‑order for consistency  
- Excludes irrelevant directories (`.git/`, `.github/`, etc.)  
- Serves as the authoritative source of truth for repo structure  

---

### **Layer 2 — Documentation Contract (`AI-DIGEST`)**
A machine‑readable specification that defines:

- How the repo is structured  
- How files relate to each other  
- How AI agents should navigate the repo  
- How versioning works  
- How automation interacts with documentation  

---

### **Layer 3 — Automation Pipeline**
Scripts + CI workflows that ensure:

- `file.index` is always up to date  
- Documentation is validated  
- Drift is detected and corrected  
- AI‑DIGEST remains consistent with the repo  

---

## ⚙️ Automation Components

### **1. File Index Generator**
Located in:

```
.scripts/update-file.index.sh
```

Script:

```
#!/usr/bin/env bash
set -euo pipefail

find . -type f \
  ! -path "./.git/*" \
  ! -path "./.github/*" \
  ! -name ".gitignore" \
  ! -name "*.aiignore" \
  ! -name "file.index" \
  | LC_ALL=C sort > file.index
```

---

### **2. GitHub Action: Auto‑Update file.index**
Located in:

```
.github/workflows/update-file-index.yml
```

Workflow:

```
name: Update file.index

on:
  push:
    branches:
      - main
      - redesign
      - "**"

jobs:
  update-file-index:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run file.index generator
        run: |
          chmod +x .scripts/update-file.index.sh
          .scripts/update-file.index.sh

      - name: Commit changes if needed
        run: |
          if ! git diff --quiet file.index; then
            git config user.name "github-actions"
            git config user.email "github-actions@github.com"
            git add file.index
            git commit -m "Auto-update file.index"
            git push
          fi
```

---

### **3. Digest Validation (future)**
A planned script that ensures:

- AI‑DIGEST references valid files  
- No missing or orphaned entries  
- No drift between structure and documentation  

---

## 🧩 How AI Uses Living Documentation

AI agents use this system to:

- Understand the repo structure  
- Fetch files deterministically  
- Avoid hallucinating paths or content  
- Maintain documentation automatically  
- Provide accurate architectural reasoning  
- Assist with onboarding and maintenance  

The combination of `file.index` + `AI-DIGEST` creates a **stable interface** between the repo and any AI system.

---

## 🚀 Roadmap

### **Phase 1 — Core Infrastructure**
- [x] Define architecture  
- [x] Create file.index generator  
- [x] Add GitHub Action for auto‑updates  
- [x] Define documentation contract  

### **Phase 2 — Validation & Enforcement**
- [ ] Digest validator script  
- [ ] CI job to enforce documentation consistency  
- [ ] Drift detection alerts  

### **Phase 3 — AI‑Assisted Documentation**
- [ ] Auto‑generate architecture diagrams  
- [ ] Auto‑summaries of code changes  
- [ ] AI‑generated changelog entries  
- [ ] AI‑assisted README updates  

### **Phase 4 — Full Living Documentation Engine**
- [ ] Self‑updating documentation  
- [ ] AI‑driven onboarding guides  
- [ ] Repo‑aware conversational assistant  
- [ ] Documentation as a service  

---

## 📦 Recommended Repository Structure

```
/
README.md
AI-DIGEST.md
file.index
.scripts/
    update-file.index.sh
.github/
    workflows/
        update-file-index.yml
docs/
    architecture/
    automation/
    ai/
```

---

## 🎯 Purpose of This Project
This repository defines the **patterns**, **scripts**, and **automation** required to implement Living Documentation in any codebase. It is intended to be cloned, forked, or referenced by other projects — including your Studio Architecture project — to ensure documentation remains accurate, deterministic, and AI‑friendly.
