# AI use

**Tool:** Claude (Anthropic).

**What it did:** read the project brief, searched for public sources, suggested the topic, wrote the code in `analysis.ipynb`, and drafted the memo and the data note.

**How the numbers are checked:** every result comes from running `analysis.ipynb`. The notebook stops if the dataset breaks the brief's rules or if the calculated fees differ from published with-VAT fees (811 and 1,275 KZT).

**Prompts (translated from Russian, shortened)**
1. Open Moodle, go to Big Data, check the syllabus and materials so we know what the final project needs.
2. Here is my Task 1. Task 2 is left.
3. Prepare Task 2 by the criteria in the brief, clear and neat. Check with me on the important decisions.
4. Here are the six stat.gov.kz price files for June to November 2026.
