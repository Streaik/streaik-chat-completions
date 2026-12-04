# streaik-chat-completions

.NET contracts for the OpenAI-compatible Chat Completions API. The library covers messages, multimodal content, tool calls and streaming chunks. [streaik-providers](https://github.com/Streaik/streaik-providers) uses these contracts across provider integrations.

## Example request

```json
{
  "model": "gpt-5.4-mini",
  "messages": [{ "role": "user", "content": "Say hi" }],
  "stream": true
}
```
