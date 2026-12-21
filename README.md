# Travel Guide Explorer Website

**Domain:** Web Development | **Difficulty:** Intermediate

Build **Travel Guide Explorer Website** to retrieve destination information from a free public API and present searchable destination listings and detailed views.

---

## Project Overview

Travellers planning trips need a convenient way to discover destinations and explore travel information. Build an interactive **Travel Guide Explorer Website** that retrieves destination information from a free public API and presents it through searchable destination listings and detailed information views.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── src/                       # Workspace for src deliverables
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Review Project Requirements & Prerequisites
Read **[REQUIREMENTS.md](./REQUIREMENTS.md)** carefully and ensure your local runtime tools (matching your chosen stack) are installed before starting.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want plain JavaScript or TypeScript alongside HTML5 and CSS3 from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Project Structure & Public API:** Set up `src/` files in the required section order and choose a free public API for destination data.
2. **API Fetching & State Rendering:** Fetch destination data and implement visible loading, empty-result, and API-error states.
3. **Destination Listing & Search:** Render at least six destinations and wire the search bar to filter by destination name or country.
4. **Destination Details View:** Handle destination selection to render name, country, description, and attraction details.
5. **Responsive Polish:** Ensure clean responsive layout across mobile, tablet, and desktop widths without horizontal overflow.
6. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `node_modules/`, virtual environments, and build outputs are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Travel Guide Explorer Website"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
