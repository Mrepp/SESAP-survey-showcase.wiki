Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

**Project Scope**

What aspects of the problem does your project solve? What components of your project are being created that apply to the problem? What is currently out of scope but could be added beyond the base product?

What are the functional requirements of your project? What are the non-functional requirements of your project?

What are the user stories in your project?
 

What are key metrics needed for your finished project?

Ex. Performance | Page load time >2 seconds

What are the risks of your project?

Ex. Inaccurate ML Recommendations
Impact: Users won't trust the product
Mitigation: Start with algorithmic, standard scoring and then add ML elements

Add links

**Functional Requirements**

* Functional Area 1: Transcript Processing Pipeline - handles raw transcript input, validation, and initial data preparation
  * FR-1.1 - Accept plain text (.txt) transcript uploads from local computer
  * FR-1.2 - Pull transcripts from /data/raw_transcripts/ repository
  * FR-1.3 - Collect required metadata (interviewId, date, format, interviewer name)
  * FR-1.4 - Collect optional demographic data (age, gender, major, year)
  * FR-1.5 - Validate minimum 300-word length requirement
  * FR-1.6 - Trigger warning for transcripts under 300 words
  * FR-1.7 - Require manual staff override for short transcripts
  * FR-1.8 - Record override approvals with staff identifier

* Functional Area 2: LLM Analysis Service - manages all AI-powered analysis via OpenRouter API

  * FR-2.1 - Integrate with OpenRouter API for LLM requests
  * FR-2.2 - Support configurable model selection (Mistral, GPT, Claude, etc.)
  * FR-2.3 - Store and version prompt templates in repository
  * FR-2.4 - Include SESAP mission and EECS context in all prompts
  * FR-2.5 - Provide JSON schema with predefined enums to LLM
  * FR-2.6 - Define category enums: summaries (6 types), themes (14 categories), timeframes (5 types), sentiment (4 types), priority (4 levels)
  * FR-2.7 - Extract 3-10 key summaries (150-300 words each) with categories and titles
  * FR-2.8 - Extract chronological timeline events (50-200 words) with timeframe classification and sentiment
  * FR-2.9 - Identify 5-15 themes with titles, descriptions, frequency counts, impact scores (1-10), actionable flags
  * FR-2.10 - Extract 5-25 notable quotes verbatim with context (2-3 sentences), tags, sentiment, significance levels
  * FR-2.11 - Cross-link themes with related quote IDs and vice versa
  * FR-2.12 - Synthesize 3-5 improvement areas with descriptions, priority, stakeholders, 2-5 action items each
  * FR-2.13 - Validate LLM output against JSON schema
  * FR-2.14 - Auto-retry failed LLM calls up to 3 times
  * FR-2.15 - Apply schema-corrective prompting on validation failures (max 3 attempts)
  * FR-2.16 - Require human intervention after 3 failed attempts
  * FR-2.17 - Initialize all embedding arrays as empty
  * FR-2.18 - Save analysis output to /review_queue/pending/ with status "pending"
  * FR-2.19 - Accept re-analysis requests from Review Interface with revision notes context
  * FR-2.20 - Maintain version history of all analysis iterations

* Functional Area 3: Human Review & Quality Assurance - staff interface for reviewing, editing, and approving LLM analyses
  * FR-3.1 - Provide review dashboard accessible to EECS staff
  * FR-3.2 - Display all pending/in-review transcripts with interviewId, anonymousId, submission date, days-in-queue
  * FR-3.3 - Allow staff assignment of reviews (status → in-review) with reviewer name and timestamp
  * FR-3.4 - Display split-pane view: original transcript | LLM analysis
  * FR-3.5 - Provide synchronized scrolling between panes
  * FR-3.6 - Highlight transcript sections when clicking analysis components
  * FR-3.7 - Enable inline editing of summaries (text, categories)
  * FR-3.8 - Enable inline editing of timeline events (descriptions, timeframes, sentiment)
  * FR-3.9 - Enable inline editing of themes (titles, descriptions, impact scores 1-10, actionable flags, categories)
  * FR-3.10 - Enable quote text editing for typo corrections only
  * FR-3.11 - Enable adding/removing tags from quotes
  * FR-3.12 - Enable editing of improvement areas (all fields, action items)
  * FR-3.13 - Support optional timestamped revision notes with section identifiers
  * FR-3.14 - Store revision notes in review.revisionNotes[] array
  * FR-3.15 - Require quality score assignment (1-10) before approval based on accuracy, completeness, SESAP alignment
  * FR-3.17 - Display loading indicator during re-analysis
  * FR-3.18 - Replace analysis with new LLM output upon successful re-analysis
  * FR-3.19 - Preserve reviewer notes when triggering re-analysis
  * FR-3.20 - Provide "Approve" action: set status → approved, record approvalDate, trigger embedding generation
  * FR-3.21 - Provide "Request Revision" action: set status → needs-revision, require notes, call LLM service with notes context, move to /review_queue/needs_revision/
  * FR-3.22 - Provide "Reject" action: set status → rejected, require justification (low quality, insufficient content, violations)

* Embedding & Search Index Generation - transforms approved analyses into searchable vector and text indexes
  * FR-4.1 - Auto-trigger embedding generation when status → approved
  * FR-4.2 - Retrieve approved JSON from repository
  * FR-4.3 - Use all-MiniLM-L6-v2 model for embeddings (configurable per deployment)
  * FR-4.4 - Record model name and dimensions in embeddings object
  * FR-4.5 - Generate embeddings for: summaries, timeline points, themes, quotes, improvement areas
  * FR-4.6 - Store embeddings as Float32 arrays
  * FR-4.7 - Insert embeddings directly into JSON document
  * FR-4.8 - Save enriched JSON to /data/analyzed_interviews/{year}/{month}/approved_json/ as SESAP_{interviewId}_{YYYYMMDD}.json
  * FR-4.9 - Extract all embeddings for FAISS WebAssembly vector index
  * FR-4.10 - Support semantic search across summaries, themes, quotes, timeline points
  * FR-4.11 - Support metadata filtering: year, demographics, theme category
  * FR-4.12 - Provide configurable similarity threshold
  * FR-4.13 - Serialize vector index for client-side loading as vector-index.json
  * FR-4.14 - Generate Lunr.js full-text index for keyword search
  * FR-4.15 - Include all text fields except raw transcripts in full-text index
  * FR-4.16 - Apply English tokenization, stemming, and field weighting (themes 1.5x, quotes 1.2x, summaries 1.0x)
  * FR-4.17 - Compress and serialize full-text index as fulltext-index.json
  * FR-4.18 - Display index generation progress and final file sizes

* Static Site Generation - creates the public-facing website pages and visualizations
  * FR-5.1 - Generate interview detail pages at /interviews/{interviewId}.html with metadata summary card
  * FR-5.2 - Display key summaries section with category badge pills
  * FR-5.3 - Display interactive D3.js timeline visualization with hover tooltips
  * FR-5.4 - Display theme cloud with bubble sizes representing impact scores (1-10 scale)
  * FR-5.5 - Display notable quotes carousel with sentiment indicators and significance badges
  * FR-5.6 - Display areas for improvement in accordion format with priority color coding
  * FR-5.7 - Display stakeholder tags on improvement areas
  * FR-5.8 - Generate Theme Explorer page at /themes/index.html with grid/list view of all themes
  * FR-5.9 - Support sorting themes by impact score and frequency
  * FR-5.10 - Support filtering themes by category
  * FR-5.11 - Generate Timeline View page at /timeline/index.html with chronological scrollable timeline
  * FR-5.12 - Support filtering timeline by year range, major, and event category
  * FR-5.13 - Generate Improvement Dashboard at /improvements/index.html with prioritized actionable list
  * FR-5.14 - Generate Demographics Insights page at /insights/index.html with aggregated statistical visualizations
  * FR-5.15 - Anonymize all demographic data in public visualizations
  * FR-5.16 - Provide interactive charts showing theme frequency by demographic group
  * FR-5.17 - Generate unified Search page at /search/index.html with combined vector + keyword search
  * FR-5.18 - Provide faceted filtering sidebar with checkboxes for categories, sentiment, year ranges, demographics
  * FR-5.19 - Display search result cards with highlighted context snippets (max 150 characters)
  * FR-5.20 - Generate home page at /index.html with overview statistics and recent interviews
  * FR-5.21 - Generate master interview list at /interviews/index.html with pagination and sorting options
  * FR-5.22 - Generate site-wide navigation menu with breadcrumbs
  * FR-5.23 - Generate 404 error page with search functionality
  * FR-5.24 - Load client-side search indexes (vector-index.json, fulltext-index.json) for interactive searching
  * FR-5.25 - Implement client-side semantic similarity search using FAISS WebAssembly
  * FR-5.26 - Implement client-side keyword search using Lunr.js

* Build & Deployment Pipeline - orchestrates build process and deploys to GitHub Pages
  * FR-6.1 - Monitor local git repository status
  * FR-6.2 - Compare local approved_json/ directory against remote GitHub Pages branch
  * FR-6.3 - Detect out-of-sync state between local and remote
  * FR-6.4 - Display number of files requiring deployment
  * FR-6.5 - List changed files (new, modified, deleted)
  * FR-6.6 - Display last successful deployment timestamp
  * FR-6.7 - Enable "Generate & Deploy" button when out-of-sync detected
  * FR-6.8 - Display real-time build progress in UI
  * FR-6.9 - Scan all approved JSON files on build trigger
  * FR-6.10 - Collect files modified since last successful deployment
  * FR-6.11 - Process all available files on first-time builds
  * FR-6.12 - Validate each JSON document against current schema version
  * FR-6.13 - Display valid files with green checkmark and document count
  * FR-6.14 - Display schema warnings with yellow icon and best-effort rendering notification
  * FR-6.15 - Display critical errors with red icon that blocks deployment
  * FR-6.16 - Aggregate valid JSON documents into build cache
  * FR-6.17 - Create metadata indexes for efficient page generation
  * FR-6.18 - Show preparation progress with file count and processing speed
  * FR-6.19 - Stage all generated HTML, CSS, JS, and index files on successful build
  * FR-6.20 - Commit uncommitted approved JSON files to repository
  * FR-6.21 - Create commit with message format: "Deploy: {date} - {file_count} interviews"
  * FR-6.22 - Push to GitHub Pages branch (gh-pages)
  * FR-6.23 - Wait up to 5 minutes for GitHub Pages to rebuild
  * FR-6.24 - Perform automated checks on 5 sample URLs (index page, random interview page, search page)
  * FR-6.25 - Display success notification with deployed site URL
  * FR-6.26 - Log deployment timestamp for future sync comparisons
  * FR-6.27 - Provide "Rollback to Previous Deployment" button in UI
  * FR-6.28 - Revert GitHub Pages branch to previous commit on rollback
  * FR-6.29 - Update local sync state to match rolled-back version
  * FR-6.30 - Display rollback confirmation with timestamp of restored version