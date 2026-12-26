# Hi, I'm Viraj

I work in decision analytics: getting business data into a shape where people can trust the numbers. I'm based in Pune, India, and I studied Electrical Engineering at NIT Jamshedpur.

## What I use day to day

- **SQL and Snowflake**: data validation, quality checks and query suites
- **Power BI**: checking reports against their source numbers
- **Python**: pandas, NumPy and matplotlib, plus some scikit-learn and TensorFlow
- **LLM automation**: small agents that summarise reports and tidy up logs

## Some things I've done

- **[csv-profiler](https://github.com/Viraj-Anand/csv-profiler)**: a small pandas script that reports missing values, duplicate rows, outliers and constant columns in a CSV file (as text or JSON), with sample data and tests.
- **[Leetcode-Solutions](https://github.com/Viraj-Anand/Leetcode-Solutions)**: 90 accepted solutions (41 Easy, 47 Medium, 2 Hard): 57 in Python grouped by technique, plus 33 from the LeetCode SQL 50 set.
- **[Amazon-ML-Challenge](https://github.com/Viraj-Anand/Amazon-ML-Challenge)**: our team's attempt at the Amazon ML Challenge: predicting a product's length with a small neural network. It scored 96.3 on the challenge's scoring formula, measured on a held-out part of the training data, with a median-by-type baseline to compare against.
- **[Primates-Classifier](https://github.com/Viraj-Anand/Primates-Classifier)**: a TensorFlow/Keras image classifier for chimpanzees, gorillas and orangutans, with a leak-free train/validation/test split, tests and CI.

## Open-source bug fixes

Bugs I found by fuzzing and fixed (with a regression test each) in forks of open-source Python libraries: about 40 merged pull requests across these.

- **[sysguard](https://github.com/Viraj-Anand/sysguard)**: 20 fixes to config parsing (ssh `Include` and quoted values) and threshold checks (NaN, bool and huge-number inputs).
- **[flatdict](https://github.com/Viraj-Anand/flatdict)**: 5 fixes to `as_dict` crashes and recursion on nested lists.
- **[deepdiff](https://github.com/Viraj-Anand/deepdiff)**: 3 fixes (Delta insert into tuples, differing deques, `.tsv` delimiter).
- **[spans](https://github.com/Viraj-Anand/spans)**, **[wirecheck](https://github.com/Viraj-Anand/wirecheck)**, **[orderly-set](https://github.com/Viraj-Anand/orderly-set)**, **[python_sparse_list](https://github.com/Viraj-Anand/python_sparse_list)**, **[expiringdict](https://github.com/Viraj-Anand/expiringdict)**, **[boltons](https://github.com/Viraj-Anand/boltons)**: 1 to 2 fixes each, including a quadratic slowdown in wirecheck.

I also have open pull requests on issues I claimed in other people's projects: [PayFlow](https://github.com/ankit-kumar-001/PayFlow/pull/23) (input bounds, stable ordering, accurate `Retry-After`), [PromptLint](https://github.com/study8677/PromptLint/pull/11) (order-independent similarity scores, multi-digit numbered lists), [portal-app](https://github.com/haseeb786-code/portal-app/pull/159) (late-submitted counts in daily summary, negated submission status, `*`/bullet/numbered rubric placeholders; [#160](https://github.com/haseeb786-code/portal-app/pull/160), [#161](https://github.com/haseeb786-code/portal-app/pull/161)) and [prd-maker](https://github.com/jcmaker/prd-maker/pull/80) (advisory for backticked assumption markers).

I also fixed 3 bugs (with regression tests) in a private portfolio-analytics project of mine: divide-by-zero and NaN results on empty or zero-cost holdings, and crashes on missing (`None`) values in the risk, benchmark and stress-test code.

## Find me

[LinkedIn](https://linkedin.com/in/viraj-anand-119085241)
