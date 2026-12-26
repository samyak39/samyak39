![Samyak Jain — Software engineer, LLM evaluation and developer tools. A patch branches into target and regression tests before the results merge.](evaluation.svg)

[Portfolio](https://samyak39.github.io/) · [LinkedIn](https://www.linkedin.com/in/samyak39/) · [LeetCode](https://leetcode.com/sam399) · [Email](mailto:samyakjainsj2002@gmail.com)

I'm **Samyak**, a software engineer at [Ethara AI](https://ethara.ai/) in Delhi NCR. I work on LLM post-training and evaluation, from designing coding tasks around pull requests to rebuilding the environments agents need to solve them.

## Interactive AI tools

Run these in a browser with the sample data, or use the CLI on your own JSON.

| Live demo | What to try | Code |
| --- | --- | --- |
| [**Spanloom**](https://samyak39.github.io/spanloom.html) | Trace a slow model call and check token costs against a budget. | [Source](https://github.com/samyak39/spanloom) |
| [**BatchScope**](https://samyak39.github.io/batchscope.html) | Compare three inference schedulers on the same simulated traffic. | [Source](https://github.com/samyak39/batchscope) |
| [**RankBench**](https://samyak39.github.io/rankbench.html) | Tune BM25 and trigram fusion, then measure gains and regressions. | [Source](https://github.com/samyak39/rankbench) |

## How do you know a coding agent fixed a bug?

[**LLM Agent Evaluation Pipeline**](https://github.com/samyak39/llm-agent-eval-pipeline) is my B.Tech dissertation project. It checks two things about a proposed patch. Does the failing test now pass? Did the tests that passed before stay green?

Try the two sample tasks locally with Python 3. The demo uses a scripted agent, so you can inspect the scoring logic without a model key.

```bash
git clone https://github.com/samyak39/llm-agent-eval-pipeline.git
cd llm-agent-eval-pipeline
python3 run_pipeline.py
```

Open `trajectory_output.json` to trace the actions behind each result. The runner also writes a Dockerfile for each task.

## Selected projects

| Project | What to try |
| --- | --- |
| [Voice shopping assistant](https://github.com/samyak39/voice-assisstant) | Add an item by voice and follow the request from the browser through FastAPI to SQLite. |
| [Shailanchal Graphics](https://shailanchal-graphics.vercel.app/) | Switch between Hindi and English on a Next.js site for a print business. |
| [Portfolio](https://samyak39.github.io/) · [Source](https://github.com/samyak39/samyak39.github.io) | Play the browser versions of my two Tkinter games, [Bounce](https://github.com/samyak39/SamBounceGame) and [Colour Game](https://github.com/samyak39/Colour-game). |

## Background

I joined Ethara AI as an LLM Post Trainee and moved into software engineering in July 2026. I studied Artificial Intelligence and Data Science at GTBIT, GGSIPU. Away from the keyboard, I play table tennis.

**Tools I work with** · Python, C++, Docker, Git, FastAPI, scikit-learn, SQL and JavaScript
