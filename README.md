# Deep GTM Agent

A conversational Go-To-Market (GTM) intelligence agent built with LangGraph, implementing deep research patterns with full transparency and user control.

## Overview

Deep GTM Agent is inspired by:
- [Deep Agents](https://blog.langchain.com/deep-agents/) - Anthropic's research on autonomous agents
- [Open Deep Research](https://blog.langchain.com/open-deep-research/) - LangChain's open-source research framework
- Hub-and-spoke architecture patterns for preventing echo chambers

## Key Features

- **Conversational Interface**: Chat-first design for natural interaction
- **Full Transparency**: See what agents are thinking and doing in real-time
- **User Control**: Approve/reject/modify agent actions at any point
- **No Echo Chambers**: Hub-and-spoke model prevents agent drift
- **Solution Research**: Test existing tools before building custom solutions

## Architecture

```
User ← → Conductor (Hub)
            ├── Research Engineer A
            ├── Research Engineer B
            ├── UX Researcher
            └── Synthesizer
```

## Research Phases

### Phase 0: Mandate Discovery
- User provides concrete references to test
- Map hypotheses to existing solutions
- Validate all URLs and access

### Phase 1: Track Definition
- Conductor synthesizes team inputs
- Create specific testing tracks
- Get user approval before proceeding

### Phase 2: Sprint Planning & Discovery
- Technical discovery and setup
- Resolve dependencies with user
- Validate execution readiness

### Phase 3: Experimentation
- Execute testing tracks in parallel
- Gather quantitative and qualitative data
- Maintain research logs

### Phase 4: Synthesis
- Analyze findings across tracks
- Create actionable recommendations
- Present clear adoption guidance

## Getting Started

```bash
# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Add your API keys

# Run the agent
python main.py
```

## Example Usage

```python
# Start a GTM research session
agent = DeepGTMAgent()

# Provide research mandate
agent.chat("I want to research the best scheduling solutions for our SaaS product. 
           Test Cal.com, Calendly, and Savvycal.")

# Agent responds with clarifying questions
# User provides additional context
# Agent creates research plan
# User approves plan
# Research begins with full transparency
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) - System design and components
- [Research Patterns](docs/RESEARCH_PATTERNS.md) - Deep research methodology
- [API Reference](docs/API.md) - Agent API documentation
- [Examples](examples/) - Sample research sessions

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - See [LICENSE](LICENSE) for details.