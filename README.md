![Devansh Awasthi — machine learning, APIs and web apps](./terminal.svg)

[LinkedIn](https://linkedin.com/in/devansh-awasthi-a828102b6) · [Email](mailto:devansh05awasthi@gmail.com) · [Repositories](https://github.com/devcode-X?tab=repositories) · [API health](https://devcodex-ai.onrender.com/health)

## Run a project

I build tools that let people inspect what a model used to reach a decision. Try tracing a study answer back to the source or comparing two crops of the same portrait.

| Live app | Try this | Code |
| --- | --- | --- |
| [Study Assistant ↗](https://devcode-x.github.io/AI-STUDY-ASSISTANT/) | Load the sample and ask what absorbs light. | [SmolLM2 · FastAPI](https://github.com/devcode-X/AI-STUDY-ASSISTANT) |
| [Deepfake AI ↗](https://devcode-x.github.io/deepfake-ai/) | Compare a private center crop with face detection on Render. | [ONNX · OpenCV](https://github.com/devcode-X/deepfake-ai) |
| [Vasuli ↗](https://devcode-x.github.io/financial-payment-recovery/) | Trace a declined payment through a recovery simulation. | [React · TypeScript](https://github.com/devcode-X/financial-payment-recovery) |
| [Disaster Dispatch ↗](https://devcode-x.github.io/AIDISASTERMANAGEMENT/) | Classify a sample message across 35 topics in this educational demo. | [scikit-learn · Flask](https://github.com/devcode-X/AIDISASTERMANAGEMENT/tree/master) |

<details>
<summary><strong>Explore the inference service</strong></summary>

[Study desk](https://devcodex-ai.onrender.com/) · [Portrait analysis](https://devcodex-ai.onrender.com/#image) · [Linux integration tests](https://github.com/devcode-X/AI-STUDY-ASSISTANT/actions/workflows/cpu.yml)

Both apps start in private mode. When you choose server processing, a single free CPU instance handles one request at a time. It can take a minute to wake up. Please use public test data.

```sh
curl https://devcodex-ai.onrender.com/api/study \
  -H 'Content-Type: application/json' \
  -d '{"task":"answer","text":"Plants absorb sunlight.","question":"What do plants absorb?"}'
```

</details>

<details>
<summary><strong>Open the developer toolbox</strong></summary>

- [LLM Eval Suite](https://github.com/devcode-X/llm-eval-suite) compares generated answers with their context and reference answers.
- [MCP Agent Tool Server](https://github.com/devcode-X/mcp-agent-tool-server) explores how assistants call tools through the Model Context Protocol.

</details>

## Contribution trail

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/devcode-X/devcode-X/output/github-contribution-grid-snake-dark.svg">
  <img alt="Animated trail across my GitHub contribution grid" src="https://raw.githubusercontent.com/devcode-X/devcode-X/output/github-contribution-grid-snake.svg" width="100%">
</picture>

[View activity](https://github.com/devcode-X?tab=overview) · [How the animation updates](https://github.com/devcode-X/devcode-X/actions/workflows/snake.yml)
