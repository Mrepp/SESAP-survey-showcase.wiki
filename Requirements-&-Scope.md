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

**Functional Requirements Overview**

* Transcript Processing Pipeline - handles raw transcript input, validation, and initial data preparation
  * Accept plain text (.txt) transcript uploads from local computer
  * Pull transcripts from /data/raw_transcripts/ repository
  * Collect required metadata (interviewId, date, format, interviewer name)

* LLM Analysis Service - manages all AI-powered analysis via OpenRouter API
  * Integrate with OpenRouter API for LLM requests
  * Include SESAP mission and EECS context in all prompts
  * Provide JSON schema with predefined enums to LLM
  * Extract 3-10 key summaries (150-300 words each) with categories and titles
  * Extract chronological timeline events (50-200 words) with timeframe classification and sentiment
  * Identify 5-15 themes with titles, descriptions, frequency counts, impact scores (1-10), actionable flags
  * Extract 5-25 notable quotes verbatim with context (2-3 sentences), tags, sentiment, significance levels
  * Cross-link themes with related quote IDs and vice versa
  * Synthesize 3-5 improvement areas with descriptions, priority, stakeholders, 2-5 action items each
  * Validate LLM output against JSON schema