# 00 – Basic AI Agent

A chat-based AI agent built in n8n, my starting point for learning AI automation.

## How it works
Chat message → AI Agent → Google Gemini (Flash) → reply, with Simple Memory so the agent remembers the conversation.

## What I learned
- Connecting an LLM to n8n through API credentials
- Debugging real errors: invalid API keys, wrong model IDs (404), overloaded models (503)
- Using retries and a fallback model for reliability

![Workflow](basic-ai-agent.PNG)
