# 📘 AI‑DIGEST — Living Documentation  
**Version:** 1.0.0  
**Purpose:** Machine‑readable contract for deterministic navigation, automation, and AI collaboration.

---

# SECTION 0 — RULES & CONTRACT
This digest defines how AI systems must interact with this repository.  
It ensures deterministic behavior, prevents hallucination, and guarantees version‑aware reasoning.

### 0.1 Deterministic Access
- The AI must never guess file paths.  
- Only files listed in `file.index` may be referenced.  
- If a file is not in `file.index`, it does not exist.

### 0.2 Version Awareness
- All file URLs require an explicit `{{GIT-REF}}`.  
- Providing the digest URL implicitly supplies `{{GIT-REF}}`.  
- The AI must not substitute a default branch or commit.

### 0.3 Automation Awareness
- `file.index` is maintained automatically by CI using `.scripts/update-file.index.sh`.  
- Manual updates are allowed but must remain deterministic.  
- The AI must treat `file.index` as the authoritative source of truth.

### 0.4 No Assumptions
- The AI must not infer folder structure, file purpose, or architecture beyond what is defined here.  
- The AI must not invent files, directories, or relationships.

---

# SECTION 1 — CANONICAL FILE INDEX
This section defines the authoritative list of all files in the repository.  
All URLs use the `{{GIT-REF}}` placeholder.

### 1.1 File Index Source
The canonical file list is stored at:

```
https://raw.githubusercontent.com/<YOUR-ORG>/<YOUR-REPO>/{{GIT-REF}}/file.index
```

### 1.2 Maintenance Note
```
file.index is generated automatically by CI using .scripts/update-file.index.sh.
It must remain deterministic, sorted, and complete.
```

### 1.3 Access Rule
The AI must load `file.index` before referencing any file in the repo.

---

# SECTION 2 — FOLDER ROOTS
This section defines the conceptual purpose of each top‑level folder.

### 2.1 Root (`/`)
- Contains project‑level documentation and contracts.  
- Includes `README.md`, `AI-DIGEST.md`, and `file.index`.

### 2.2 `.scripts/`
- Contains deterministic automation scripts.  
- Primary script: `update-file.index.sh`.

### 2.3 `.github/workflows/`
- Contains CI workflows.  
- Primary workflow: `update-file-index.yml`.

### 2.4 `docs/`
- Contains human‑readable documentation.  
- Subfolders may include:
  - `architecture/`
  - `automation/`
  - `ai/`

---

# SECTION 3 — ARCHITECTURE SUMMARY
This repository implements a **Living Documentation Engine** composed of three layers:

### 3.1 Structural Inventory
`file.index` provides a deterministic, machine‑readable list of all files.

### 3.2 Documentation Contract
`AI-DIGEST.md` defines:
- navigation rules  
- versioning rules  
- automation expectations  
- AI behavior constraints  

### 3.3 Automation Pipeline
Scripts + CI ensure:
- `file.index` stays accurate  
- documentation remains aligned with the repo  
- drift is detected and prevented  

This architecture ensures that documentation is always correct, always current, and always safe for AI consumption.

---

# SECTION 4 — ASSISTANT BEHAVIOR
This section defines how AI systems must behave when interacting with this repo.

### 4.1 File Access
- Always load `file.index` first.  
- Never reference files not listed in `file.index`.

### 4.2 Updates & Modifications
- The AI may propose documentation updates.  
- The AI must not modify automation scripts unless explicitly instructed.  
- The AI must preserve determinism in all outputs.

### 4.3 Reasoning Boundaries
- The AI must base reasoning on the repo’s actual structure.  
- The AI must not hallucinate architecture or undocumented relationships.

### 4.4 Digest Integrity
- The AI must treat this digest as the authoritative contract.  
- If inconsistencies are detected, the AI must notify the user.

---

# SECTION 5 — FUTURE EXTENSIONS
This digest anticipates future Living Documentation features:

- Digest validation scripts  
- Drift detection CI  
- Auto‑generated diagrams  
- AI‑generated changelog summaries  
- Self‑updating documentation engines  

These may be added in future versions of the digest.

---

# END OF DIGEST

