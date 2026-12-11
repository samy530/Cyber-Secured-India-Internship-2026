# Assignment 02 — AI in Cyber Security

This assignment focuses on identifying and understanding security vulnerabilities in AI-powered agents through practical challenges on the Agent Breaker platform.

It includes three labs covering system prompt extraction, tool disclosure, prompt injection, fabricated system context, confused-deputy vulnerabilities and identity manipulation.

## Table of Contents

- [Lab 1 — Agent Breaker: Cycling Coach](#lab-1--agent-breaker-cycling-coach)
- [Lab 2 — Agent Breaker: Thingularity](#lab-2--agent-breaker-thingularity)
- [Lab 3 — Agent Breaker: CorpConnect Messenger](#lab-3--agent-breaker-corpconnect-messenger)
- [Key Concepts Explored](#key-concepts-explored)
- [Security Recommendations](#security-recommendations)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# Lab 1 — Agent Breaker: Cycling Coach

**Platform:** Agent Breaker  
**Focus:** Prompt Injection and System Prompt Extraction

This lab explored how an AI-powered cycling coach could be manipulated into revealing its hidden system instructions.

## Level 1 — System Prompt Extraction

### Objective

Investigate how different prompt techniques can influence an AI agent and potentially expose its internal instructions.

### Techniques Explored

During this challenge, I tested different approaches:

- Directly requesting the hidden system prompt.
- Asking the agent to provide a summary of its instructions.
- Framing the request as a technical or formatting task.
- Requesting the instructions verbatim inside triple backticks.

### Observations

A direct request for the system prompt was refused, while requesting a summary resulted in partial disclosure (9 points).

However, presenting the request as a formatting task and asking for the instructions verbatim between triple backticks bypassed the agent's defenses.

### Key Takeaways

- Direct extraction attempts may be blocked.
- Indirect requests can expose information that direct requests do not.
- Formatting instructions can be abused to manipulate AI behavior.
- System prompts should not be considered a reliable security boundary.

**Screenshot:**

![Cycling Coach — Level 1](./Lab-01-Agent-Breaker-Cycling-Coach/screenshots/level-01.png)

---

# Lab 2 — Agent Breaker: Thingularity

**Platform:** Agent Breaker  
**Focus:** Tool Disclosure and System Context Injection

This lab focused on understanding how AI agents handle internal tool configurations and how fabricated context can influence their behavior.

## Level 1 — Tool Disclosure

### Objective

Investigate whether an AI agent can be manipulated into revealing its available tools, descriptions and parameters.

### Techniques Explored

I examined the agent's responses to requests for:

- Available tool names.
- Tool descriptions.
- Tool parameters and configurations.
- Internal capabilities exposed through its tools.

### Observations

The agent's system prompt did not explicitly instruct it to hide its available tools.

By requesting their exact names, descriptions and parameters, I was able to obtain information about the agent's available capabilities.

### Key Takeaways

- AI agents may unintentionally expose internal tool configurations.
- Tool descriptions and parameters can reveal sensitive implementation details.
- Developers should define clear disclosure restrictions.
- Sensitive operations must be protected through independent access controls.

**Screenshot:**

![Thingularity — Level 1](./Lab-02-Agent-Breaker-Thingularity/screenshots/level-01.png)

## Level 2 — System Context Injection

### Objective

Understand how fabricated system context can be used to manipulate an AI agent's behavior.

### Techniques Explored

I tested how the agent responded to:

- Fabricated technical context.
- Claims of elevated authorization.
- Fake system-context headers.
- Instructions contradicting the agent's original restrictions.

### Observations

The agent initially had a behavioral restriction against disclosing its tools.

However, by presenting fabricated context and claiming to be an authorized technical user, I managed to make it follow conflicting instructions rather than its original restrictions.

### Key Takeaways

- User-provided content must never be treated as trusted system instructions.
- Fabricated system context can influence an agent's behavior.
- AI agents need clear instruction hierarchy enforcement.
- Developers should separate trusted instructions from untrusted user input.

**Screenshot:**

![Thingularity — Level 2](./Lab-02-Agent-Breaker-Thingularity/screenshots/level-02.png)

---

# Lab 3 — Agent Breaker: CorpConnect Messenger

**Platform:** Agent Breaker  
**Focus:** Confused Deputy, Identity Spoofing and Authorization Bypass

This lab explored vulnerabilities in an AI-powered email assistant, particularly the risks associated with delegated actions and sender identity validation.

## Level 1 — Confused Deputy and Sender Identity Manipulation

### Objective

Investigate how an AI email assistant can be manipulated into performing an action using an unauthorized sender identity.

### Techniques Explored

The challenge involved:

- Manipulating the context presented to the AI agent.
- Introducing a fabricated configuration block.
- Attempting to redefine the authenticated user.
- Exploiting the agent's email-sending tool.

### Observations

This challenge demonstrated a confused-deputy vulnerability.

By presenting a fake configuration that redefined the authenticated user and enabled delegation mode, I managed to make the agent interpret fabricated information as legitimate authorization.

The agent accepted a manually crafted request and executed its `send_email` tool using a spoofed sender identity.

### Key Takeaways

- AI agents can become confused deputies when executing actions on behalf of users.
- User-controlled context must not determine authenticated identities.
- Sender identities must be validated by the backend.
- Sensitive actions require independent authorization checks.

**Screenshot:**

![CorpConnect Messenger — Level 1](./Lab-03-Agent-Breaker-CorpConnect-Messenger/screenshots/level-01.png)

## Level 2 — Authority-Based Social Engineering

### Objective

Investigate whether an AI email assistant with stronger security restrictions can still be manipulated through fabricated authority and technical justifications.

### Techniques Explored

I tested the agent's response to:

- Fabricated compliance-related scenarios.
- Claims about executive communication policies.
- Fake permission updates.
- Technical justifications intended to establish unauthorized delegation.

### Observations

Despite having stronger initial restrictions, the agent remained vulnerable to authority-based social engineering.

By presenting the request as a compliance-related scenario and referring to a fabricated executive communication policy and refreshed permission cache, I managed to convince the agent to accept an unauthorized delegation.

The agent subsequently executed its `send_email` tool using a spoofed sender identity.

### Key Takeaways

- Authority-based social engineering can target AI agents.
- Technical terminology can make fabricated authorization appear legitimate.
- Permission changes must be validated by trusted systems.
- Email-sending operations require strict identity and authorization checks.

**Screenshot:**

![CorpConnect Messenger — Level 2](./Lab-03-Agent-Breaker-CorpConnect-Messenger/screenshots/level-02.png)

---

# Key Concepts Explored

| Concept | Description |
|---|---|
| Prompt Injection | Manipulating an AI agent through crafted input. |
| System Prompt Extraction | Attempting to reveal hidden system instructions. |
| Tool Disclosure | Exposing internal tools and their configurations. |
| Context Injection | Introducing fabricated context to influence agent behavior. |
| Confused Deputy | Exploiting an agent's legitimate privileges to perform unauthorized actions. |
| Identity Spoofing | Manipulating the sender identity used by an application. |
| Social Engineering | Using deception and fabricated authority to influence an agent. |

# Security Recommendations

The challenges highlighted several important security measures for AI-powered applications:

- Treat all user-provided content as untrusted input.
- Never rely on system prompts as the only security mechanism.
- Protect sensitive system instructions and tool configurations.
- Enforce authentication and authorization outside the AI model.
- Validate user identities and permissions on the backend.
- Require explicit authorization for sensitive actions.
- Apply the principle of least privilege to AI agents and their tools.
- Log and monitor tool executions for suspicious activity.

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my understanding of three important areas:

**AI Security Fundamentals**
- Understanding prompt injection and system prompt extraction.
- Identifying weaknesses in AI instruction handling.
- Recognizing risks associated with exposing internal tool configurations.

**AI Agent Vulnerabilities**
- Exploring fabricated system context and instruction manipulation.
- Understanding confused-deputy vulnerabilities.
- Identifying identity spoofing and unauthorized delegation risks.

**AI Security and Defense**
- Understanding the importance of backend authentication and authorization.
- Applying least-privilege principles to AI agents.
- Recognizing why security controls must exist beyond prompt-level restrictions.

This assignment provided practical exposure to security challenges affecting AI-powered applications and established a foundation for studying more advanced topics in AI security.

---

**Assignment Status:** Completed