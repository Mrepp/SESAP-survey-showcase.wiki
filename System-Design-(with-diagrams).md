The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.
Key Feature Designs (optional) - As new features are added, record the specific design changes that were necessary to add the feature. Useful for testing, release notes, etc.

**System Design**

What is the tech stack for your project? What is the front end made with? Backend? Database layer? External integrations?

**System Dependencies**

* System Software and Libraries
  * LLM Analysis Service: OpenRouter API, Mistral AI
  * Front-end: JavaScript, Chakra UI, Next.js, D3.js
  * Site Generation: GitHub Pages, GitHub Actions
  * Embedding and Search: all-MiniLM-L6-v2, Lunr.js, FAISS
* System Hardware: No special hardware required
* Data: EECS Student Experience Story Archive


The system/architecture diagram should include how these connect to each other and how the system works together.
![Interview analysis flow from new interview to updated SESAP analysis page]()

How does the data flow?

What are some steps on how the user flows through the project at each step?

What are some key assumptions that help the project become feasible?

What are the core components? How does the database work? How do the APIs work?

What are the different features and what are the technical components of each feature?

Provide some links

[Design Document](https://docs.google.com/document/d/1J9hchz2RrAbYgzgHuDJQqsyREMks9vHuBulBDVhIXsw/edit?usp=share_link)