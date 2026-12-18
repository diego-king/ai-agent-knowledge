# AI Agent Knowledge — Editing Rules

## Canonical repository
- GitHub: `diego-king/ai-agent-knowledge`
- Branch: `main`
- Persistent study files (four canonical paths):
  - Python language/general interview: `docs/python-interview.html`
  - Python data structures and algorithms: `docs/python-data-structures-and-algortihm.html`
  - University AI Agent / LLM Engineering course material index, organized by topic: `docs/university-ai-agent-courses.md`
- YouTube AI Agent conceptual short-video course index: `docs/youtube-ai-agent-courses.md` (user-authorized fourth study source; vendor/creator content is allowed here only).
- `README.md` and this `AGENTS.md` are maintenance metadata, not additional knowledge sources.

## Required read / write workflow
1. Save only when the user requests a persistent update, revision or addition. Identify the relevant canonical path above.
2. Fetch latest content and blob SHA from GitHub `main` before writing; for Codex/Git workspaces, synchronize the branch first.
3. Merge into the SAME path while keeping all useful existing information, working links, headings, examples, code, styles and interactive behavior.
4. Do not create `-v2`, `-final`, timestamp copies, new folders or parallel versions of a canonical note.
5. Resolve concurrent changes by fetching again and reconciling. Never force-push or silently overwrite another writer.
6. Commit changes and return the actual GitHub commit URL only after verifying the write.
7. If the current environment cannot read or write GitHub, clearly state the limitation instead of claiming an update is saved.

## Dropbox mirror after Python updates
- GitHub `main` is the only source of truth. Dropbox contains reading mirrors only; never merge Dropbox edits back into GitHub automatically.
- Keep stable filenames (no date/version suffixes). Exact mappings:
  - `docs/python-interview.html` → `/Study/Agentic AI Prep/python-interview.html`
  - `docs/python-data-structures-and-algortihm.html` → `/Study/Agentic AI Prep/python-data-structures-and-algortihm.html`
- After every assistant-made update to either Python guide has been committed to GitHub, immediately fetch the latest committed guides and synchronize these two Dropbox paths, replacing outdated mirrors in place. The user authorized this ongoing replacement workflow on 2026-11-12; do not create timestamped duplicates. Preserve exact HTML bytes and mutual links.
- Check the current GitHub head and Dropbox destination contents before writing; skip unchanged files. Use an available overwrite-capable Dropbox API or the user's locally synchronized Dropbox folder when available. The upload-only connector cannot overwrite existing files: do not retry it on a name conflict or delete files merely to work around that limitation.
- Verify the saved mirrors against the committed GitHub content (byte equality or SHA-256; check remote completion where available). Report actual success, partial success, or a blocked mirror honestly. A successful GitHub commit alone is not a completed Dropbox sync.
- Preserve unrelated files and historical study material. This is an after-edit workflow, not a scheduled polling task or a webhook for changes made by others.

## Format requirements
- The two Python sources are FULL HTML guides; preserve their inline CSS/JavaScript, diagrams, responsive styling, interactive exercises, and mutual links:
  - `python-interview.html` → `python-data-structures-and-algortihm.html`
  - `python-data-structures-and-algortihm.html` → `python-interview.html`
- University courses remain ONE comprehensive Markdown file, organized by Topic, with official lecture / PDF / PPTX / notes links, course-and-semester labels, cross-topic indexing and original verification status. Do not replace it with a brief course summary.
- **University-only scope (mandatory for all future updates):** `docs/university-ai-agent-courses.md` contains exclusively university-provided AI Agent / LLM Engineering courses and their official university or instructor-linked lecture slides, lecture notes, syllabi, and course code. Before adding or editing an entry, verify the university affiliation, course identity, semester/year when available, and the official source URL. A university course's explicitly linked GitHub teaching repository is allowed; a standalone vendor course or generic open-source tutorial is not. Exclude LangChain Academy, commercial/vendor training, standalone framework tutorials, and non-university bootcamps, even when their topics match. Preserve historical statistics and avoid inflating university course counts. Apply this rule to manual edits and scheduled automations alike.
- **YouTube beginner-first scope (mandatory for all future manual and scheduled edits):** `docs/youtube-ai-agent-courses.md` is for a learner new to AI Agent Engineering who wants a systematic **general-purpose** Agent foundation (Fundamentals, Tool Calling/MCP, Memory/Context, Architectures, Multi-Agent, RAG, Evaluation/Safety, Production Reliability). Include only concept/architecture teaching **≤20:00 minutes** (strict maximum), ideally 5–15 minutes; **videos over 20:00 must not be added even as supplementary recommendations**. If duration is unverified, retain `Needs Review` and remove the entry if it proves >20:00. Deprioritize Voice/Vision/real-time multimodal specialties, product marketing, and code-only demos; a specialty course is eligible only as an explicitly labelled supplemental exception when its underlying architecture broadly transfers.
- **YouTube evergreen, vendor-neutral, principles-first admission (mandatory for manual and scheduled edits):** Apply the latest index §1.1 before scoring. Prefer durable concepts, mechanisms, architectures, design trade-offs and failure modes transferable across models, frameworks and cloud providers; assess whether core lessons could remain valuable in 2–3 years, not as a guarantee. Vendor channels are welcome, but product-specific implementation may only illustrate independently useful principles. Exclude videos primarily about a company's proprietary product, SDK/API usage, console configuration, version releases or deployment walkthroughs, even as B supplements. Prefer older accurate evergreen lessons over newer platform-specific tutorials; search both recent releases and uncatalogued classics. Preserve existing entries and translation history; reassess them gradually and replace only with verified better alternatives, without unverified rescoring or archiving.
- **YouTube publication date and staleness policy (mandatory):** For every YouTube entry retain **only one date field**, the original YouTube Published Date (`YYYY-MM-DD`), verified from YouTube search/video metadata; if unavailable use `待核`. Do not record content-update dates or per-video last-reviewed dates. Every monthly scan still checks age-related obsolescence and technical accuracy following latest `docs/youtube-ai-agent-courses.md` section 1.6 and its 6-month/3-month/monthly content review cadence. Publication age triggers reassessment, not automatic removal. Archive only confirmed broken, inaccurate, API/SDK-incompatible or clearly superseded material and preserve video ID, original publication date, specific reason, replacement link, and all HeyGen translation history for deduplication.
- **YouTube ranking and deduplication (mandatory):** Before each update, reread the latest criteria in `docs/youtube-ai-agent-courses.md`; apply beginner relevance and cross-platform transferability 30, accuracy and durable validity 25, principles-first clarity 20, curriculum structure 15, length/information density 10; recency alone earns no bonus and failure of the admission gate cannot be overridden by a high score. Prefer A ≥85, B 75–84, otherwise defer. Normalize and deduplicate **YouTube video IDs** across all topics and the archive. Also compare **learning objectives and conceptual overlap**: different titles/videos covering the same point should not automatically become multiple must-watch entries. Choose the most transferable, durable, principle-focused and accurate main recommendation; then compare clarity and length; label genuinely useful alternatives as optional, noting overlap. Each video has one primary topic; cross-link rather than duplicating. Prefer up to five genuinely new nonredundant videos per monthly scan; report no additions when none qualify. Verify channel, video URL, **YouTube original publish date**, duration, access and current technical correctness before assigning `Current`; otherwise `Needs Review`. Do not invent metadata or treat previously catalogued videos as new.
- Explain in Chinese with original technical terminology in English. Avoid introducing unsupported factual claims into sourced course notes.
- No secrets, personal/sensitive data or unauthorized copyrighted full-text resources.

Do not reintroduce `data/`, `assets/`, `code/` or `notes/` folders unless the user explicitly asks.
