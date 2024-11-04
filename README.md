# Spec-Based AI Coding
> Learn to generate tons of code with spec-based AI coding


## Setup

- Install dependencies: `uv sync`
- Copy `.env.sample` to `.env` and set your OPENAI_API_KEY and/or ANTHROPIC_API_KEY
- Run the script: `uv run main`
- Start aider in architect mode: 
  - With OpenAI + Anthropic (**Recommended**): `aider --o1-preview --architect --editor-model claude-3-5-sonnet-20241022`
  - With OpenAI: `aider --o1-preview --architect`
- Use a 'clean up' aider instance for fast code changes: `aider --sonnet` or `aider`
