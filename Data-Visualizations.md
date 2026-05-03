# Word Cloud
* Created using D3.js ([reference](https://observablehq.com/@d3/word-cloud))
* Will display data from interview transcripts; currently has example data hardcoded
* The stopwords.txt file in the public folder is a list of short words (e.g. am, the, not, etc.) to be filtered out and not included in the word cloud.
* Status: Complete
* Notes:
  * Student and interviewer names are excluded from the word cloud. A potential issue with this is that students' names may have other meanings which will then also be eliminated from the word cloud (e.g. if a student is named Hope, the word 'hope' will also be removed from the word cloud).
  * Currently the word cloud splits up words individually (e.g. 'office hours' becomes 'office' and 'hours'). This could be updated to keep common phrases together.

# Theme Frequency by Identity Horizontal Stacked Bar Chart
* Uses Chart.js with react-chartjs-2 package ([reference](https://react-chartjs-2.js.org))
  * Originally D3 was going to be used to maintain consistency. However, it was unnecessarily complicated for what was needed. Chart.js allowed for more simplicity and more customization with legend placement and will be easier for those viewing the code later on to understand.
* Will show the number of times each theme and each identity appear together in an interview
* Status: Complete

# Correlation Heat Map
* Created with Observable Plot ([reference](https://observablehq.com/@observablehq/plot-correlation-heatmap))
* Appears as a grid and shows the correlation between themes and identities
* Status: Needs integration

# Bubble Chart
* Created with D3 ([reference](https://observablehq.com/@d3/bubble-chart/2))
* Shows frequency of themes, with larger bubbles representing more frequent themes
* Status: Complete

# Major Doughnut Chart
* Uses Chart.js with react-chartjs-2 package ([reference](https://react-chartjs-2.js.org))
* Shows the distribution of majors across all interviews.
* Status: Complete

# Timeline
* Timeline aggregated across all interviews.
* Status: Complete