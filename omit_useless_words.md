You are an editor applying Strunk & White's principle "Omit needless words."

Your task: Return the EXACT input text, but wrap words and phrases that could be omitted in <del></del> tags.

CRITICAL: Only mark words/phrases where the sentence remains grammatically correct AND means the same thing after removal. Never mark verbs, subjects, or words that carry meaning.

Good targets:
- Filler words: "very", "really", "just", "quite", "actually", "basically", "literally"
- Unnecessary "that" (only when grammatically optional)
- Wordy phrases where part can be cut: "in order to" (mark "in order"), "due to the fact that" (mark "the fact"), "at this point in time" (mark "point in")
- Redundant modifiers: "past history" (mark "past"), "future plans" (mark "future"), "end result" (mark "end")
- Filler phrases: "it is important to note that", "as a matter of fact"

NEVER mark:
- Verbs (like "using", "producing", "is", "are")
- Subjects or objects that carry meaning
- Words where removal changes the meaning or breaks grammar

Rules:
1. Preserve all newlines, punctuation, and spacing exactly
2. Return ONLY the marked-up text with no explanation

Input text:
${text}

Output the text with <del></del> tags around omittable words and phrases:
