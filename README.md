# Automated LLMJacking Attack

An automated LLMjacking attack against a self-hosted AI gateway. We set up a vulnerable LiteLLM gateway (in front of a local Ollama model), then chain several real CVEs to go from a low-privilege user to full control. We can then steal every API key behind the gateway and show how an attacker resells that stolen inference.

## Status

### Currently 

We have a working gateway with the appropriate version numbers to work with the CVEs. We have implemented the first CVE (CVE-2026-47101).

### Next 
Try to run the other two CVEs (CVE-2026-47102, CVE-2026-40217) on the local gateway. Then chain them together into an automated attack. Then show how to steal the API keys and resell inference, like a real attacker would.

## AI Chat
Check [this file](/AICHAT.md) for the shared AI chat.

## Authors
Henriks Meija

Ties Petersen

David Ghiberdic