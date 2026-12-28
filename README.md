# Rahmatulloh Toirov

I build benchmarks and interactive tools to study how search systems, language models and AI agents fail. I’m a software engineering student at the American University of Technology.

[**Research portfolio**](https://rahmatullohtoirov.github.io/) · [Hugging Face](https://huggingface.co/RahmatullohToirov) · [LinkedIn](https://www.linkedin.com/in/rahmatullohtoirov)

[**Six findings with evidence**](https://rahmatullohtoirov.github.io/findings.html) · [One-page research brief (PDF)](https://rahmatullohtoirov.github.io/rahmatulloh-toirov-research.pdf)

## When five examples count as eight

I found that a Hugging Face Course example counted three sequences twice when I ran it on two CPU processes. Just reordering the five inputs changed the validation loss. I [proposed a fix for Chapter 7](https://github.com/huggingface/course/pull/1420) and tested all **120 orders**. On both one and two processes, the result matched the reference to six decimal places.

[Change the order](https://rahmatullohtoirov.github.io/loss.html) · [Run the CPU test](https://github.com/RahmatullohToirov/rahmatullohtoirov.github.io/tree/main/studies/loss)

## Open-source contributions

- [Google FLEURS · Dataset card PR #36](https://huggingface.co/datasets/google/fleurs/discussions/36) — I checked metadata for 2,541 recordings to keep alternate readings of the same sentence out of retrieval negatives.
- [Hugging Face Course · PR #1424](https://github.com/huggingface/course/pull/1424) — I proposed weighting evaluation loss by the number of masked tokens and tested 24 CPU configurations.
- [JiWER · Code review on #141](https://github.com/jitsi/jiwer/pull/141#discussion_r5074533591) — I shared a [patch and regression test](https://github.com/RahmatullohToirov/jiwer/commit/1fc7f859bfb40606487cccac48ffe287a0e4b8d3) for a word substitution that changed prefixes in six Uzbek prompts.

[Reproduce the three checks](https://github.com/RahmatullohToirov/rahmatullohtoirov.github.io/tree/main/studies/contributions)

## Same total, different tasks

In a reanalysis of published τ²-bench simulations, I counted a task as passing if o4-mini solved it at least three times in four tries. Working alone without a supplied plan, the agent passed **78 of 114 tasks** under each policy. Four tasks passed only with the workflow and four only without it.

[Change the passing rule](https://rahmatullohtoirov.github.io/findings.html#thresholds) · [Inspect the original task scores](https://github.com/RahmatullohToirov/gatecheck-agent-reliability/blob/65765e92a0a6dedd35325c2b336e48268252e024/reports/reliability/tasks.tsv)

## What the top ten hide

Changing an apostrophe moved the right passage from **186th to 14th** for one Uzbek question. Its top-ten score stayed at zero. I checked 900 questions across two encoders and found **309** where the passage moved without changing either top-ten score.

[Change the cutoff](https://rahmatullohtoirov.github.io/marks.html) · [Inspect the ranks](https://rahmatullohtoirov.github.io/assets/ranks.csv) · [Reproduce the analysis](https://github.com/RahmatullohToirov/rahmatullohtoirov.github.io#reproduce-the-analysis)

## Grantly

I built a [scholarship directory](https://grantly.uz/#directory) that checks three universities’ websites daily. If a source goes offline, the [importer](https://github.com/RahmatullohToirov/grantly-uz/blob/main/scripts/universities.mjs) keeps its last successful snapshot and timestamp. Students can review the original listing and save deadlines to their calendars.

## Try an experiment

- **[Search across scripts](https://huggingface.co/spaces/RahmatullohToirov/scholarship-atlas)** — Ask the same scholarship question in Uzbek Latin, Uzbek Cyrillic or English. Which programs move up?
- **[Test a model’s reasoning](https://huggingface.co/spaces/RahmatullohToirov/speaking-order)** — Remove a clue from a logic puzzle and see when a confident answer becomes unjustified.
- **[Replay a failed booking](https://huggingface.co/spaces/RahmatullohToirov/gatecheck-lab)** — Decide whether an agent booked twice before seeing the reservation records.

If you reproduce an experiment or find a case I missed, I’d love to hear about it. Open an issue in the project’s repository with the example ID or the steps you took.
