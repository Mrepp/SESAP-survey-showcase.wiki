# Word Cloud
* Created using D3.js
* Will display data from interview transcripts; currently has example data hardcoded
* The stopwords.txt file in the public folder is a list of short words (e.g. am, the, not, etc.) to be filtered out and not included in the word cloud.
* Status: Done

# Theme Frequency by Identity Horizontal Stacked Bar Chart
* Uses Chart.js with react-chartjs-2 package
  * Originally D3 was going to be used to maintain consistency. However, it was unnecessarily complicated for what was needed. Chart.js allowed for more simplicity and more customization with legend placement and will be easier for those viewing the code later on to understand.
* Will show the number of times each theme and each identity appear together in an interview
* Status: In-progress, nearly done

# World Map
Depending on what information is given in interviews, I would like to include a world showing where students are from (data would be anonymized on the map).
* Will likely use D3, unless we come across something that caters specifically to this type of data visualization
* Status: Not yet started