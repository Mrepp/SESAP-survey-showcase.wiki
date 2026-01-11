Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

**Project Scope**

What aspects of the problem does your project solve? What components of your project are being created that apply to the problem? What is currently out of scope but could be added beyond the base product?

What are the functional requirements of your project? What are the non-functional requirements of your project?

What are the user stories in your project?
 
Ex. As a beginner hiker, I want recommendations that match my fitness level so I can hike safely. (For a hiking recommendation app)

What are key metrics needed for your finished project?

Ex. Performance | Page load time >2 seconds

What are the risks of your project?

Ex. Inaccurate ML Recommendations
Impact: Users won't trust the product
Mitigation: Start with algorithmic, standard scoring and then add ML elements

Add links

**Functional Requirements**

Functional Area 1: Transcript Processing Pipeline
Handles raw transcript input, validation, and initial data preparation
* Accept plain text (.txt) transcript uploads from local computer
* Pull transcripts from /data/raw_transcripts/ repository
* Collect required metadata (interviewId, date, format, interviewer name)