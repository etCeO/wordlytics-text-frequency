# 📚 Wordlytics: Word Frequency Counter

**An interactive text analysis tool that extracts, processes, and visualizes word frequency patterns from uploaded text files.**

[**🌐 View the Live Demo**](https://etceo.github.io/wordlytics-text-frequency/)

---

## 📖 Overview

**Wordlytics** is a lightweight text-processing and word frequency analysis utility originally developed in Python. It reads `.txt` files, processes their contents, identifies individual words, and calculates how frequently each word appears throughout the document.

The original program demonstrates foundational Python concepts, including file handling, string manipulation, dictionary-based data structures, and algorithmic sorting.

The project was subsequently extended into an interactive, browser-based application through an AI-assisted development and prompt engineering workflow. The web interface builds upon the original text-processing functionality by introducing file uploads, user-controlled analysis, structured frequency tables, and graphical representations of commonly occurring vocabulary.

Beyond displaying raw word counts, the browser-based application incorporates additional filtering to emphasize more descriptive vocabulary, particularly nouns and key action verbs, while excluding common stop words and less informative terms.

By combining foundational programming techniques with interactive data presentation, Wordlytics demonstrates how a traditional text-processing script can evolve into an accessible text analytics application.

### ✨ Key Features

- **Text File Upload:** Import `.txt` documents for automated word frequency analysis.
- **Text Ingestion:** Read and process the contents of uploaded text files.
- **Text Cleaning:** Normalize and prepare textual input for consistent word counting.
- **Dictionary-Based Frequency Tracking:** Use key-value data structures to record each word and its corresponding occurrence count.
- **Algorithmic Sorting:** Organize words according to their calculated frequencies.
- **Structured Results Table:** Present analyzed vocabulary in a readable table containing individual words and their occurrence counts.
- **Top-Five Vocabulary Analysis:** Highlight five frequently occurring, meaningful words through a graphical bar chart.
- **Stop-Word Filtering:** Exclude common words such as articles, conjunctions, and pronouns from the featured vocabulary analysis.
- **Vocabulary Refinement:** Emphasize descriptive terms, particularly nouns and key action verbs, while filtering less informative expressions.
- **Alphabetical Chart Ordering:** Arrange the selected top-five vocabulary labels alphabetically for easier comparison.
- **Output Row Limiting:** Restrict the displayed frequency table to the first 100 rows to maintain a manageable results interface.
- **Literature-Inspired Visual Design:** Incorporate an English literature-themed interface that complements the application's text-analysis purpose.

> **Core concept:** Transform raw textual content into structured frequency data and visual insights through automated text processing and interactive presentation.

---

## 🔍 Text Processing & Computational Foundation

Wordlytics is built around a straightforward text analytics workflow: ingest textual data, clean and normalize its contents, count word occurrences, organize the resulting data, and present the findings.

The original Python implementation provides the computational foundation for these operations.

### 1. Text File Handling & Ingestion

The original program reads `.txt` files and extracts their contents for processing.

Text files provide a simple and accessible input format for analyzing written material, including:

- Essays and academic papers.
- Literature and short stories.
- Articles and other written documents.
- Research notes and general text collections.

The program begins by accessing the file contents and preparing the text for subsequent analysis.

### 2. Text Cleaning & Normalization

Before calculating word frequencies, textual content must be processed into a consistent format.

Typical text-cleaning operations include:

- Converting text to lowercase to avoid treating capitalization variants as separate words.
- Removing or separating punctuation.
- Extracting individual word tokens.
- Normalizing whitespace.
- Excluding empty or invalid tokens.

For example:

```text
Original Text:
"The quick brown fox jumps over the fox."

Normalized Words:
the, quick, brown, fox, jumps, over, the, fox
```

Normalization helps ensure that words are counted consistently rather than being treated as separate entries because of capitalization or punctuation.

*The exact cleaning rules should follow the original Python implementation.*

### 3. Dictionary-Based Frequency Tracking

Wordlytics uses Python dictionaries to track the occurrence of individual words.

A dictionary stores each unique word as a key and its corresponding frequency as a value.

For example:

```python
word_counts = {
    "the": 2,
    "quick": 1,
    "brown": 1,
    "fox": 2,
    "jumps": 1,
    "over": 1
}
```

The general counting process involves:

1. Iterating through the cleaned word tokens.
2. Checking whether each word already exists in the dictionary.
3. Incrementing its frequency if it has already been encountered.
4. Creating a new dictionary entry if it is encountered for the first time.

An illustrative implementation is:

```python
word_counts = {}

for word in words:
    word_counts[word] = word_counts.get(word, 0) + 1
```

This approach provides an efficient way to track unique vocabulary and its frequency throughout a document.

### 4. Algorithmic Sorting & Structured Output

After frequency counting is complete, the resulting dictionary can be converted into a structured collection of word-count pairs.

The collection is then sorted according to occurrence frequency, allowing the most frequently appearing words to be identified.

An illustrative Python operation is:

```python
sorted_words = sorted(
    word_counts.items(),
    key=lambda item: item[1],
    reverse=True
)
```

The resulting data can be presented in a structured format:

| Word | Frequency |
|---|---:|
| the | 2 |
| fox | 2 |
| brown | 1 |
| jumps | 1 |
| over | 1 |
| quick | 1 |

The exact ordering of words with equal frequencies depends on the sorting and tie-breaking behavior of the implementation.

### 5. Computational Characteristics

| Characteristic | Description |
|---|---|
| **Input** | Plain-text `.txt` files |
| **Processing** | Text normalization and tokenization |
| **Data Structure** | Python dictionaries |
| **Frequency Tracking** | Word occurrence counting |
| **Sorting** | Frequency-based organization |
| **Output** | Structured word-frequency results |
| **Typical Time Complexity** | \(O(n + k\log k)\) |
| **Space Complexity** | \(O(n + k)\) |

Where:

- \(n\) represents the number of tokens in the document.
- \(k\) represents the number of unique words.

The estimated time complexity assumes dictionary-based frequency counting with average constant-time lookups, followed by sorting the unique word entries.

---

## 📊 Interactive Web Experience

The browser-based version extends the original Python program by introducing a more accessible workflow for importing, analyzing, and interpreting textual content.

Rather than requiring users to execute a Python script locally, the interface allows them to upload a document and initiate the analysis directly through a browser.

### File Upload & Analysis Workflow

The web application organizes the analysis process around a straightforward sequence:

1. Select and upload a `.txt` file.
2. Submit the document for analysis.
3. Process the text and calculate word frequencies.
4. Display the resulting word-count table.
5. Explore the featured vocabulary through a top-five bar chart.

This workflow transforms a command-line-oriented text-processing utility into an interactive application.

### Structured Word Frequency Table

The results table presents analyzed vocabulary alongside its corresponding occurrence count.

To keep the interface manageable when analyzing larger documents, the displayed table is limited to the first 100 rows.

This provides users with a readable overview of the results without overwhelming the interface with an unnecessarily long list.

### Top-Five Vocabulary Visualization

One of the key extensions introduced during web development was a bar chart highlighting five frequently occurring descriptive words.

Unlike a conventional frequency ranking that simply selects the five most common words, this visualization incorporates vocabulary filtering.

The filtering approach is designed to exclude:

- Common stop words, including *the*, *and*, *is*, and *a*.
- Pronouns and other common grammatical terms.
- Less informative expressions and placeholders, such as *let* and *get*.
- Other words that contribute relatively little descriptive value.

The objective is to emphasize more meaningful vocabulary, particularly nouns and key action verbs.

The resulting five words are then arranged alphabetically in the chart for easier visual comparison.

> **Important distinction:** The top-five chart is a filtered vocabulary visualization, not a complete linguistic or grammatical analysis. Unless a part-of-speech tagging system is implemented, filtering should be understood as a rule-based approximation rather than guaranteed identification of every noun and action verb.

### Literature-Inspired Visual Identity

The interface incorporates an English literature-inspired aesthetic to complement the application's focus on written content.

This design direction helps distinguish Wordlytics from a conventional numerical calculator or generic data-processing interface.

The visual presentation aims to balance:

- Readability and clear information hierarchy.
- Consistent typography.
- Structured analytical outputs.
- Intuitive file-upload interactions.
- Accessible graphical representations.

---

## 🧠 The Vision Behind Ethan LLM Works

Wordlytics is part of **Ethan LLM Works**, an independent, self-directed initiative exploring the intersection of Large Language Models (LLMs), software development, and interactive application design.

The initiative is built around a central question:

**How can existing programming projects be transformed into accessible, interactive web applications through structured AI-assisted development?**

Traditional programming projects often begin as standalone scripts, command-line applications, or academic exercises. Although these projects demonstrate important computational concepts, their functionality may be less accessible to individuals who do not have the necessary programming environment or technical background.

Ethan LLM Works explores how large language models can help bridge this gap by transforming original Python, Java, and C++ programs into interactive browser-based simulations, calculators, and computational tools.

Rather than treating AI as a one-step code-generation solution, the initiative uses LLMs as development collaborators throughout an iterative process involving code interpretation, implementation, interface design, testing, and refinement.

### 🎯 Core Objectives

- **Explore LLM-Assisted Development:** Apply large language models to practical software development and rapid application prototyping.
- **Develop Prompt Engineering Workflows:** Structure progressive instructions to guide code conversion, feature implementation, and interface refinement.
- **Bridge Programming and Web Technologies:** Explore how existing algorithmic programs can be translated into accessible browser-based experiences.
- **Connect Computation with Visualization:** Present underlying computational operations through intuitive graphical interfaces.
- **Evaluate AI-Generated Implementations:** Review, test, and refine generated applications rather than relying exclusively on initial model outputs.
- **Demonstrate Practical AI Applications:** Showcase how LLM tools can support interactive application development beyond conventional code generation.

### 💡 Why Ethan LLM Works?

The initiative is not simply about translating code between programming languages. It explores the broader development process involved in transforming an existing computational concept into an application that people can interact with and understand.

Each project provides an opportunity to experiment with:

1. Analyzing original source code and identifying its core functionality.
2. Translating program logic into browser-compatible implementations.
3. Structuring applications around intuitive user inputs and outputs.
4. Developing visual identities that complement each project's purpose.
5. Testing functionality, identifying limitations, and refining the user experience.
6. Preparing interactive applications for public access and deployment.

Wordlytics illustrates this philosophy by extending a traditional Python text-processing program into an interactive application that combines automated frequency counting with structured data presentation and vocabulary visualization.

---

## ⚙️ Development & Implementation

### Original Python Implementation

Wordlytics originated as a Python program designed to read text files and calculate word frequencies.

Its computational foundation combines several fundamental programming concepts:

- File handling and text ingestion.
- String manipulation and normalization.
- Tokenization and text cleaning.
- Dictionary-based frequency tracking.
- Algorithmic sorting.
- Structured data output.

These operations provide the functional foundation for the browser-based application.

### AI-Assisted Web Conversion

The original Python program was subsequently transformed into an interactive HTML-based application through an iterative prompt engineering workflow.

The development process progressed beyond basic code conversion, introducing file upload functionality, structured results, filtered vocabulary analysis, graphical visualization, and interface refinements.

### 🔄 Prompt Engineering & Iterative Design

A central component of Wordlytics was the progressive refinement of the web interface through targeted prompts.

Rather than attempting to specify every requirement in one initial instruction, the workflow introduced functionality and design improvements incrementally.

Each prompt addressed a particular aspect of the application, allowing the interface to evolve from a basic word frequency calculator into a more comprehensive text analytics experience.

#### Sample Prompt Engineering

**1. Core Implementation — Python-to-HTML Conversion**

```text
Turn this Python word frequency program into an html website.
```

*Objective: Establish the initial browser-based application using the original Python program as the functional reference.*

**2. File Upload Integration — Text Ingestion**

```text
Let users upload a text file and see word counts.
```

*Objective: Introduce document upload functionality so users can analyze their own text files directly through the interface.*

**3. User Interaction — Submission Handling**

```text
Add a submit button to analyze the text.
```

*Objective: Establish a clear user-controlled action for initiating text processing and displaying results.*

**4. Structured Output — Frequency Table**

```text
Format the output as a table (word + count).
```

*Objective: Organize the resulting frequency data into a readable two-column table.*

**5. Thematic Styling — Literature-Inspired Design**

```text
Modify the background to reflect an English literature theme.
```

*Objective: Establish a visual identity that reflects the application's focus on written content and textual analysis.*

**6. Typography — Visual Consistency**

```text
Ensure all fonts are consistent with the webpage.
```

*Objective: Improve the interface's visual cohesion by standardizing typography across its components.*

**7. Vocabulary Analysis — Filtered Top-Five Bar Chart**

```text
Add a bar chart below results that shows the top 5 common words with counts sorted in alphabetical order, avoiding pronouns, common words (the, and, is, a, etc.), non-descriptive placeholders (let, get, etc.), and only focusing on nouns and key action verbs.
```

*Objective: Extend the application beyond raw frequency counting by introducing a filtered vocabulary visualization that emphasizes more descriptive terms.*

**8. Performance & Presentation — Table Row Limiting**

```text
Now limit the output in the table only to the first 100 rows.
```

*Objective: Keep the displayed results manageable when processing larger text documents.*

### Development Progression

| Stage | Development Focus | Resulting Enhancement |
|---|---|---|
| 01 | Core implementation | Basic browser-based word frequency calculator |
| 02 | File upload integration | User-provided `.txt` document ingestion |
| 03 | Submission handling | Interactive analysis trigger |
| 04 | Structured output | Word-frequency results table |
| 05 | Visual identity | English literature-inspired interface |
| 06 | Typography refinement | Consistent font styling |
| 07 | Vocabulary visualization | Filtered top-five bar chart |
| 08 | Output optimization | Results table limited to 100 rows |

> **Development takeaway:** Effective prompt engineering is an iterative process. Initial functionality provides the foundation, while targeted refinements progressively expand an application's capabilities, improve its usability, and introduce new ways to interpret its output.

---

## 🛠️ Technologies & Tools

| Technology / Tool | Application |
|---|---|
| **Python** | Original text-processing and word frequency program |
| **HTML** | Browser-based application structure |
| **CSS** | Interface styling, typography, and visual presentation |
| **JavaScript** | Browser-side file processing, text analysis, and interactive chart functionality |
| **Large Language Models** | AI-assisted code conversion, prompt engineering, and iterative refinement |
| **GitHub Pages** | Website hosting and deployment |

*The original Python implementation and browser-based application may use different underlying implementations of the same text-processing logic.*

---

## 🚀 Getting Started

### Explore the Live Application

The easiest way to experience Wordlytics is through the deployed web application:

**[🌐 Launch Wordlytics: Word Frequency Counter](https://etceo.github.io/wordlytics-text-frequency/)**

Upload a `.txt` document and submit it for analysis to explore the resulting word frequencies and filtered vocabulary visualization.

### Run the Original Python Program

To explore the original Python implementation locally:

1. Clone or download the repository.
2. Ensure Python is installed on your machine.
3. Navigate to the project directory.
4. Execute the Python script.

```bash
python wordlytics.py
```

*The command assumes the original Python file is named `wordlytics.py`. Replace it with the actual filename if necessary.*

---

## ⚖️ Technical Attribution & Disclaimer

Wordlytics is an independent project developed as part of the broader Ethan LLM Works initiative.

The original Python, Java, and C++ programs featured throughout this initiative are independently developed works. The AI-assisted web interfaces are experimental extensions of those projects, intended to explore the practical applications of large language models in software development and interactive application design.

**Regarding authorship and implementation:**

- The original Python script, text-processing logic, dictionary-based frequency counting, and underlying algorithmic operations are my own work.
- The browser-based interface was developed with assistance from large language models through structured prompting and iterative refinement.
- I do not claim exclusive originality or ownership of AI-generated website code, layouts, or design implementations.
- My contribution includes the original programming work, project direction, requirements definition, prompt engineering, system structuring, implementation evaluation, testing, and refinement.

The resulting application is presented as a proof-of-concept demonstrating AI-assisted development, rapid prototyping, and the transformation of traditional computational programs into interactive web experiences.

It is not represented as an entirely human-authored web codebase or as a production-grade natural language processing platform.

**Analytical scope:** Wordlytics performs basic text cleaning and word frequency analysis. Its filtered vocabulary visualization should not be interpreted as a comprehensive linguistic analysis, sentiment analysis, or guaranteed grammatical classification system.

---

## 👨‍💻 Author

**Ethan E. Lopez**

Independent Developer | Data Science Graduate | AI-Assisted Development Enthusiast

- **Email:** [ethan.lopez.ernesto@gmail.com](mailto:ethan.lopez.ernesto@gmail.com)
- **Live Application:** [Wordlytics: Word Frequency Counter](https://etceo.github.io/wordlytics-text-frequency/)
- **Broader Initiative:** Ethan LLM Works

---

## 🗺️ Potential Future Enhancements

- [ ] Expand supported file formats beyond plain-text `.txt` documents.
- [ ] Introduce configurable stop-word filtering.
- [ ] Improve noun and verb identification through part-of-speech tagging.
- [ ] Add additional text statistics, including total word count, unique word count, and average word length.
- [ ] Introduce frequency visualizations for the most common words and vocabulary categories.
- [ ] Add configurable table sorting and filtering.
- [ ] Support exporting analyzed results as CSV or TXT files.
- [ ] Improve handling of large documents and processing efficiency.
- [ ] Enhance accessibility and responsive behavior across different devices.

---

## 📚 Final Thoughts

Wordlytics demonstrates how traditional text-processing techniques can be extended into a more interactive analytical experience through AI-assisted development.

By combining original Python file handling, string manipulation, dictionary-based frequency counting, and algorithmic sorting with iterative prompt engineering and visual design, the project explores how large language models can help bridge the gap between foundational programming and accessible text analytics.

As part of Ethan LLM Works, Wordlytics represents an ongoing exploration of how existing code can be reimagined through rapid prototyping, thoughtful interface design, and practical applications of large language models.

**Ethan LLM Works — Transforming original code into interactive experiences through AI-assisted development.**
