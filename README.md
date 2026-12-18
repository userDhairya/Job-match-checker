# Job-Match Checker

Paste a job description and your CV, and see which keywords match and which are missing.

**Live demo:** *[Job checker](https://userdhairya.github.io/Job-match-checker/)*

## What it does

- Finds important skills and terms in a job description (Python, SQL, Databricks, AWS, APIs, LLMs and about 70 more), plus other frequently repeated words.  
- Checks which of them appear in your CV.  
- Shows a match percentage, matched keywords, missing keywords (sorted by how often they appear in the job description) and the top three gaps to consider.

## Privacy

Everything runs in your browser. Your CV and the job description are never uploaded, stored or sent anywhere. There is no backend.

## How it works

- Single `index.html` file: HTML, CSS and vanilla JavaScript, no frameworks and no dependencies.  
- A curated skills list with aliases (for example `pyspark` counts as Spark, `github actions` counts as CI/CD).  
- Matching uses regular expressions with word boundaries, so "Java" does not match "JavaScript" and "SQL" does not match "MySQL".  
- Each keyword is weighted by how often it appears in the job description (capped), with skills weighted higher than generic terms.  
- The scoring logic is a pure function (`analyze`), so it can be tested in Node without a browser.

## How I built it

Built in about an hour with an AI coding assistant (Claude): I defined the idea and requirements, reviewed the generated code, tested it against real job descriptions, and fixed false matches (for example "js" matching inside "Next.js").

## Limitations

- It is a keyword matcher, not an understanding of meaning. Synonyms not in the list are missed.  
- The skills list is focused on data and software roles.  
- A high score does not guarantee a good fit. Only add a keyword to a CV if it is true.

## Ideas for next steps

- Phrase-level matching and synonyms.  
- Export the gap list.  
- Add domain skill lists (marketing, finance).

## Results
<img width="714" height="385" alt="image" src="https://github.com/user-attachments/assets/a9bb3136-4145-4935-8aa2-a1bfbb3c56e7" />

