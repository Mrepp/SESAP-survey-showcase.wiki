Analysis.py serves as the main function to converting the transcript text into a JSON-formatted output, and serves as the middle to end steps from the speech-to-text LLM service. Basic_analysis() serves as the main tool that takes in a raw interview transcript and returns a JSON-structured output file, along with tagged themes that are used in the search function in the main static site for users to search and filter for. 

The following breaks down the important functions and the code for the file. 


def basic_analysis(transcript: str):
    """
    Uses the raw transcript text to produce a JSON-structured format
    """

   ** # generates a JSON structured summary field with truncating the         **
    **# inputted transcript.**

    summary = transcript[:200] + ("..." if len(transcript) > 200 else "")

    # Basic theme extraction using keyword matching
    themes = []

    # transript text is converted to lowercase
    # themes are detected towards keyboard detection, and tagged in the output
    # for example, if "education" is mentioned, the transcript is tagged with the
    # keyword. 

    if "education" in transcript.lower():
        themes.append({"name": "Education", "importance": 0.5})
    
    if "career" in transcript.lower():
        themes.append({"name": "Career", "importance": 0.4})

    # if none of the given themes are detected, will set the video under the generic
    # "general" tag
    # will try to remove the feature later as we add more themes and keywords

    if not themes:
        themes.append({"name": "General", "importance": 1.0})

    # splits into paragraphed format

    paragraphs = [p.strip() for p in transcript.split("\n") if p.strip()]

    # splits into semantic sections in the output

    semantic_chunks = []
    for i, paragraph in enumerate(paragraphs, start=1):
        semantic_chunks.append({
            "id": i,
            "text": paragraph,
            "embedding": []
        })

    return {
        "meta": {
            "interview_id": "file-input",
            "length_chars": len(transcript),
            "num_paragraphs": len(paragraphs),
        },
        "summary": summary,
        "themes": themes,
        "timeline": [],
        "semantic_chunks": semantic_chunks,
        "recommendations": [
            {"text": "Collect more interviews for comparison."}
        ]
    }


def analyze_transcript(transcript: str, llm_client=None):
    """
    Transcript analysis using a public API, also handles error handling for LLM
    """

    # runs using basic_analysis function 

    result = basic_analysis(transcript)

    # checks functionality for llm, will force an output

    if llm_client:
        from .llm import analyze_with_llm
        try:
            result["llm_analysis"] = analyze_with_llm(transcript, llm_client)

        # basic error handling

        except Exception as e:
            result["llm_analysis_error"] = str(e)

    return result
