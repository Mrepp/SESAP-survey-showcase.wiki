## Winter Term
| Period | Focus |
| -------- | ------- |
| Weeks 1-3 | Transcript Processing Pipeline, LLM Analysis |
| Weeks 4-6 | Human Quality and Assurance Dashboard, Embedding and Search Index Generation, Build and Deployment Pipeline |
| Weeks 7-9 | Static Site Development and Integration |

####  Current Status (3/9/26)
Our alpha version satisfies a substantial portion of the original functional requirements. Administrators of the SESAP page can paste interview transcript text, approve the generated analysis, and automatically update the corresponding interview page. The previous cold-start issue has been resolved, and the interface now follows an OSU-aligned UX design. On the frontend, the Home page, Interviews page, Improvements page, and core Search functionality are integrated, though search filtering remains incomplete.

The Interview Details page is functional but requires edits to its tab content to better align with the JSON structure. The Insights, Timeline, and Themes sections still require full integration along with design and formatting adjustments. This includes improving the Insights bubble cloud formatting and updating the Timeline layout. The speech-to-text feature is approximately 95 percent complete. While it runs correctly in a local environment, it still needs to be integrated into Cloudflare and tested with longer interview recordings.

The next phase will focus on completing the remaining integrations and refining unfinished components across the system. Priorities include implementing the remaining frontend sections, finalizing search filtering, refining the Interview Details tab structure, and completing the speech-to-text deployment in Cloudflare. Additional testing with longer interviews will help confirm reliability and performance at larger scales. Development will continue through iterative improvements informed by mentor feedback while ensuring that all original functional requirements are fully implemented before the final release.

## Spring Term
| Period | Focus |
| -------- | ------- |
| TBD | Perform quality checks on transcripts, summaries, metadata, embeddings, and search behavior. |
| TBD | Stress test build processes and confirm stable deployment. |
| TBD | Resolve remaining issues and complete interface polishing for reviewers and end users. |
| TBD | Finalize the full transcription pipeline to enable reliable processing of new interviews. |
| Final weeks | Deliver final documentation and present the completed SESAP platform. |
