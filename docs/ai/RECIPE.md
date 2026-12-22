# Build an OpenAI GPT Live voice agent with Python

Use Agora's Python SDK to place an OpenAI GPT Live voice agent in an Agora channel. GPT Live handles speech input, reasoning, and speech output as one MLLM stage. The included browser client publishes microphone audio and displays transcripts, agent state, and latency metrics.

| Item | Value |
| --- | --- |
| SDK | `agora-agents==3.0.0b1` |
| Provider | `openai_gpt_live` |
| Model | `gpt-live-1` |
| Voice | `cedar` |
| Backend | Python and FastAPI |
| Web client | Next.js |

## Prerequisites

- Python 3.10 or newer
- [Bun](https://bun.sh/)
- [Agora CLI](https://github.com/AgoraIO/cli)
- An Agora project with an App ID and App Certificate
- An OpenAI API key with GPT Live access

## Run the recipe

Clone the repository and install its dependencies:

```bash
git clone git@github.com:AgoraIO-Community/OpenAI-Agora-Voice-Agents-Python.git
cd OpenAI-Agora-Voice-Agents-Python
bun run setup
```

Use the Agora CLI to select a project and write its credentials to `server/.env.local`:

```bash
agora login
agora project use <your-project-name-or-id>
agora project env write server/.env.local --template standard
```

Add your OpenAI key to `server/.env.local`:

```dotenv
OPENAI_API_KEY=your_openai_api_key
```

Start the FastAPI backend and Next.js client:

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000), allow microphone access, and select **Start conversation**.

## Configure GPT Live

The backend creates the MLLM and starts a session with the browser's channel and UID:

```python
import os

from agora_agent import AsyncAgora
from agora_agent.agentkit import Agent
from agora_agent.agentkit.vendors import OpenAIGPTLive


async def start_agent(channel: str, agent_uid: str, user_uid: str):
    # Area is optional. The default host is https://agents.api.agora.io.
    client = AsyncAgora(
        app_id=os.environ["AGORA_APP_ID"],
        app_certificate=os.environ["AGORA_APP_CERTIFICATE"],
    )

    # GPT Live owns turn detection, so the agent sets no turn_detection.
    agent = Agent(
        client=client,
        instructions="You are a concise and helpful voice assistant.",
        greeting="Hello! How can I help?",
        messages=[
            {"role": "user", "content": "My name is Arlene."},
            {"role": "assistant", "content": "Nice to meet you, Arlene."},
        ],
    ).with_mllm(
        OpenAIGPTLive(
            api_key=os.environ["OPENAI_API_KEY"],
            model="gpt-live-1",
            voice="cedar",
        )
    )

    session = agent.create_async_session(
        channel=channel,
        agent_uid=agent_uid,
        remote_uids=[user_uid],
        idle_timeout=30,
        max_duration=3600,
        audio_scenario="chorus",
    )
    session_id = await session.start()
    return session_id, session
```

The complete sample generates an RTC+RTM client token before starting the agent; the SDK mints the agent token itself. The browser and agent join the same channel with different UIDs, and `remote_uids` identifies the browser user whose audio the agent should process.

## Customize the conversation

| Python option | Request field | Purpose |
| --- | --- | --- |
| `Agent(instructions=...)` | `agent.instructions` | Persistent system instructions |
| `Agent(greeting=...)` | `agent.greeting.text` | Requested opening line |
| `Agent(messages=...)` | `agent.messages` | Prior user and assistant turns |
| `OpenAIGPTLive(voice=...)` | `agent.pipeline.mllm.params.voice` | Output voice |
| `OpenAIGPTLive(api_key=...)` | `agent.pipeline.mllm.credential.fields.api_key` | BYOK OpenAI key |

Use instructions for system behavior and `messages` to continue an earlier conversation. Keep credentials and conversation history on the server.

## Stop the agent

Retain the session returned by `start_agent` and stop it when the call ends:

```python
await session.stop()
```

For a multi-worker deployment, store lifecycle ownership in shared state or route start and stop requests to the same worker.

## Verify the project

```bash
bun run verify:backend
bun run verify:web
```

See the [project README](../../README.md) for architecture, deployment, configuration options, and troubleshooting.
