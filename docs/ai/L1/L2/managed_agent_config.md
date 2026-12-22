# OpenAI GPT Live Agent Config

> **When to Read This:** Load this document when changing the Python GPT Live agent, greeting, credentials, or session options.

The backend integration lives in `server/src/agent.py`. `Agent.__init__` reads the Agora credentials and `OPENAI_API_KEY`, then constructs the v3 `AsyncAgora` client. No area is set: the SDK defaults to the global host `https://agents.api.agora.io`.

```python
self.client = AsyncAgora(
    app_id=self.app_id,
    app_certificate=self.app_certificate,
)

agora_agent = AgoraAgent(
    client=self.client,
    instructions=self.instructions,
    greeting=self.greeting,
    messages=self.prior_messages,
).with_mllm(OpenAIGPTLive(api_key=self.openai_api_key, model="gpt-live-1", voice="cedar"))
```

`OpenAIGPTLive` emits `agent.pipeline.mllm` with `vendor: "openai_gpt_live"`, `model: "gpt-live-1"`, `url: wss://api.openai.com/v1/live/sessions`, a BYOK `credential`, and `params.voice`. GPT Live owns turn detection. Do not add `.with_stt()`, `.with_llm()`, or `.with_tts()` to this demo.

Required server environment:

```bash
AGORA_APP_ID=...
AGORA_APP_CERTIFICATE=...
OPENAI_API_KEY=...
```

`AGENT_GREETING` and `AGENT_INSTRUCTIONS` are optional. `AGENT_PRIOR_MESSAGES` accepts a JSON array of user/assistant text turns and is sent as `agent.messages`, separately from the instructions. Sessions keep numeric RTC identities serialized as strings and keep `remote_uids` as an array. Session options are `idle_timeout=30`, `max_duration=3600`, and `audio_scenario="chorus"` (sent as `transport.audio_scenario`). Started sessions are stored in a worker-local map by session ID. Stop calls the retained session, or `client.stop_agent(agent_id)` when this worker has none; already-stopped sessions count as success.

Run `server/venv/bin/pytest server/tests -q` and `bun run build` after changes.
