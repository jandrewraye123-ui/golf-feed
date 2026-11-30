# A/B Test Plan: Home Page Headline

MKTG:4400 Digital Marketing, Project Deliverable 3
Site: https://jandrewraye123-ui.github.io/golf-feed/

**Note on timing:** This plan is committed on November 30, 2026, which is after the November 9 plan deadline. It is committed before any trial is run, so the commit timestamp still shows the plan existed before the results.

## Page and element

- **Page:** Home page (index.html)
- **Element changed:** the main headline (H1) only. Everything else on the page is identical.
- **Version A (current page, index.html):** "Golf’s creator world, all in one clubhouse"
- **Version B (variant, index-b.html):** "Golf content creators and golf social media, all in one clubhouse"

Version B is the keyword headline from my Deliverable 2 on-page plan. It contains my two home page target queries ("golf content creators", 90 searches a month, and "golf social media", 110 searches a month, Semrush). Before rolling it out, I want to know whether it costs anything with actual visitors compared to the more casual headline.

**Protecting rankings:** index-b.html has a noindex tag and a canonical tag pointing to index.html, and it is not in sitemap.xml.

## Hypothesis

Version B will get a higher share of "yes" answers than version A.

Reasoning: Version B tells a visitor in plain words what the site covers (golf content creators and golf social media), while version A's "creator world" is vaguer. A visitor who is looking for golf creators to follow should recognize faster that the site is for them. This could turn out wrong: the keyword headline could read as stiff or generic and lower the yes rate, or the headline may not matter at all because the rest of the page is the same.

## Visitors, model, and prompt

- **Model:** Claude Haiku 5.5 (Anthropic), same model and default settings for every trial
- **Each trial:** a fresh agent conversation with no memory of other trials
- **Persona and prompt:** the exact text in prompt.txt, word for word in every trial. The only part that changes is the page text inserted at {PAGE}: page_A.txt or page_B.txt. The two page files differ only in the headline.
- **How the page is shown:** as full page text, the same way in every trial
- **Assignment:** decided before any trial runs, with Python's random generator (seed 20261130) shuffling 50 A and 50 B. The full list is in assignments.csv.

## Primary outcome

Whether the visitor says it would bookmark the site: "Answer: yes" = 1, "Answer: no" = 0. The one-sentence reason is recorded but not scored.

## Sample size and timing

100 trials (50 A, 50 B). I will run all 100 and will not stop early or drop any trial. Expected completion: November 30 to December 1, 2026. Any output that does not follow the answer format will be recorded as-is and reported, not dropped.

## Comparison and what counts as support

I will compare the yes rate in A and B and report the difference with a two-sided Fisher's exact test. The hypothesis is supported if B's yes rate is higher than A's and p < 0.05. Any other result (B lower, or no significant difference) does not support it, and I will report that.
