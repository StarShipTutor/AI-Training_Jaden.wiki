## AI Failure Modes
[Parent Page](Home)

### Introduction to AI Failure Modes

Artificial intelligence systems are powerful tools for reasoning, pattern recognition, and decision support, but like all complex systems they exhibit predictable patterns of failure. Just as aviation, medicine, and civil engineering study accidents to improve safety, understanding how AI systems fail is essential to using them responsibly. The purpose of this section is to establish a clear vocabulary for discussing AI reliability so that we can design workflows and systems that anticipate and manage these behaviors rather than being surprised by them.

### Hypoxia - [Page](AI-Hypoxia)

Hypoxia describes a condition in which an AI system loses continuity of context or state. When this happens, the model may continue producing fluent responses while missing critical assumptions or earlier information that should guide the answer. The result can appear coherent but diverges from the intended problem. Hypoxia is particularly important in multi-step reasoning, long conversations, and agent systems where maintaining conceptual continuity across decisions is essential.

### Hallucination - [Page](AI-Hallucination)

Hallucination occurs when an AI system generates information that sounds plausible but is factually incorrect or unsupported by evidence. Because language models are designed to produce coherent text, they may fill gaps in knowledge with confident-sounding statements even when reliable information is unavailable. While hallucinations are often discussed as simple factual errors, they can also include fabricated references, invented explanations, or incorrect interpretations presented with high confidence.

### World Failure - [Page](AI-World-Failure)

World Failure occurs when an AI system applies the wrong model of the situation—the wrong “world”—to the problem it is trying to solve. In this case the reasoning may be internally consistent and technically correct, but it operates within assumptions that do not match the user’s intent or the real environment. For example, an AI might interpret a practical business question as a purely technical optimization problem, or answer a beginner’s question as if the audience were an expert. Because the response can appear coherent and well-reasoned, World Failure is often harder to detect than simple factual errors. Recognizing when an AI has selected the wrong interpretive frame is therefore an important skill in using AI systems effectively.

### Other AI Failure Modes - [Page](Other-AI-Failure-Modes)

The three failure modes described above—Hypoxia, Hallucination, and World Failure—
capture the most common structural problems observed in AI-assisted reasoning.
However, real-world use reveals additional behaviors that do not always fit neatly
into these categories.

This section briefly introduces several other important AI failure patterns.
These are not part of the core framework but are useful to recognize in practice,
especially when working with complex workflows or agent systems.