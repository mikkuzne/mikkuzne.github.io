---
layout: page
title: Bedrock stateful guardrails · security threat check
description: Checks agent tool calls before they run (gated preview, November 2026)
img:
importance: 3
category: work
giscus_comments: false
---

**Role:** science contributor (security threat check) · **Announced:** November 29, 2026 (gated preview) · [Announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/)

Stateful guardrails in Amazon Bedrock Guardrails evaluate each request with the application's system prompt and relevant session history, not only the current message. The **security threat check** reviews user prompts and agent tool calls before a tool runs. It flags connections to domains and IP addresses that AWS threat intelligence marks as malicious, commands that expose credentials or escalate privileges, and tool calls that break a security principle given the session so far. The application can then stop the call, ask the user to confirm it, or log it.
