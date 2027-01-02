# Rahmatulloh Toirov

I build tools for testing AI agents and language models. I’m interested in the failures that average scores hide. I study software engineering at the American University of Technology in Tashkent.

[Portfolio](https://rahmatullohtoirov.github.io/) · [Hugging Face](https://huggingface.co/RahmatullohToirov) · [LinkedIn](https://www.linkedin.com/in/rahmatullohtoirov) · [Research brief (PDF)](https://rahmatullohtoirov.github.io/rahmatulloh-toirov-research.pdf)

## Can an agent win more often and become less reliable?

I reanalyzed published τ²-bench results for o4-mini working alone on 114 telecom tasks. With a detailed workflow, it succeeded on **329 of 456 attempts**, up from 307. But it solved **58 tasks on all four tries**, down from 69. Sixteen tasks lost their perfect record and five gained one.

I built [Gatecheck](https://github.com/RahmatullohToirov/gatecheck-agent-reliability) to find which tasks changed. [Explore the original runs](https://rahmatullohtoirov.github.io/gatecheck-agent-reliability/reliability.html#o4-mini/solo/none) or [install the Python package](https://github.com/RahmatullohToirov/gatecheck-agent-reliability/releases/tag/python-v0.6.0) and [compare your own agent](https://github.com/RahmatullohToirov/gatecheck-agent-reliability/blob/main/COMPARE.md).

## More tools

| Project | What you can try |
| --- | --- |
| [Prefix Lab](https://github.com/RahmatullohToirov/qwen-prefix-benchmark) | [Compare CPU timings](https://rahmatullohtoirov.github.io/qwen-prefix-benchmark/platforms.html) and see when splitting a prompt changes the answer. |
| [Inkrelay](https://github.com/RahmatullohToirov/inkrelay-human-in-the-loop) | [Review handwritten digits](https://rahmatullohtoirov.github.io/inkrelay-human-in-the-loop/digits.html) or [install the library](https://github.com/RahmatullohToirov/inkrelay-human-in-the-loop/releases/tag/python-v0.5.0) to [review your own classifier’s predictions](https://github.com/RahmatullohToirov/inkrelay-human-in-the-loop/blob/main/GUIDE.md#review-class-probabilities). |
| [EvalIntegrity](https://github.com/RahmatullohToirov/evalintegrity) | [Check whether each example counts once](https://pypi.org/project/evalintegrity-audit/) and receives its intended weight. |
| [Grantly](https://github.com/RahmatullohToirov/grantly-uz) | [Search scholarships](https://grantly.uz/#directory), check university sources and save deadlines. |

## Open-source contributions

- **TorchEval** · I proposed a [fix for weighted AUROC across devices](https://github.com/meta-pytorch/torcheval/pull/252) and checked it against [two independent calculations](https://github.com/RahmatullohToirov/rahmatullohtoirov.github.io/tree/main/studies/contributions#torcheval-weighted-auroc).
- **JiWER** · My [review](https://github.com/jitsi/jiwer/pull/141#discussion_r5074533591) caught six unintended word substitutions. I [verified the revised patch](https://github.com/jitsi/jiwer/pull/141#discussion_r5075165426) on 345 distinct speech transcripts.
- **Hugging Face Course** · I proposed corrections to the [causal](https://github.com/huggingface/course/pull/1420) and [masked](https://github.com/huggingface/course/pull/1424) language model evaluation examples in Chapter 7.

## Work with me

[Count distinct prompts in Prefix Lab](https://github.com/RahmatullohToirov/qwen-prefix-benchmark/issues/1) with Python and the included data, or [repeat a caching experiment on a Linux Arm64 CPU](https://github.com/RahmatullohToirov/qwen-prefix-benchmark/issues/2). I’m especially interested in results that differ from mine.
