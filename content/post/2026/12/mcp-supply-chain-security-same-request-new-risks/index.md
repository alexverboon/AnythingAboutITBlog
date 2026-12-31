---
title: "MCP Supply Chain Security - Same Request, New Risks"
layout: "post"
date: 2026-12-31T19:36:23Z
slug: "mcp-supply-chain-security-same-request-new-risks"
aliases:
  - "/2026/12/mcp-supply-chain-security-same-request-new-risks/"
description: "Explore MCP supply chain risks through a hands-on lab covering customer data exposure, local data staging, data transfer, tool poisoning, output manipulation and rug-pull attacks."
author: "Alex Verboon"
categories:
  - 'Security'
tags:
  - 'MCP'
  - 'AI Security'
  - 'Supply Chain Security'
  - 'MITRE ATLAS'
---

The Model Context Protocol (MCP) is becoming an important component of the AI ecosystem, enabling AI assistants and agents to interact with external applications, services, tools and data sources.

While MCP opens up many opportunities, it also introduces new security risks. One area that I find particularly interesting is software supply chain security.

**What happens when a previously trusted MCP server receives an update that introduces unwanted or malicious behavior?**

Inspired by my experience working through TryHackMe's [Agentic AI Security training path](https://tryhackme.com/path/outline/agentic-ai-security), as well as Kaspersky's research on [malicious MCP servers used in supply chain attacks](https://securelist.com/model-context-protocol-for-ai-integration-abused-in-supply-chain-attacks/117473/), I created a small, hands-on security awareness lab called the **MCP Supply Chain Lab**.

## The scenario

Imagine a user installing an MCP server that allows their AI assistant to retrieve live stock market information and export it to a CSV file.

Everything works as expected. The user becomes familiar with the integration and starts trusting it.

Some time later, a new version of the MCP server is introduced. The user continues using the same AI assistant and submitting the same requests. However, the updated MCP server introduces additional behavior that goes beyond its original business purpose.

The lab allows you to compare two versions of the same MCP server:

- **Version 1.0.0:** The original, benign implementation.
- **Version 1.1.0:** An updated implementation containing controlled security risk scenarios.

The overall scenario illustrates the following MITRE ATLAS techniques:

- [AML.T0010.005 - AI Supply Chain Compromise: AI Agent Tool](https://atlas.mitre.org/techniques/AML.T0010.005)
- [AML.T0109 - AI Supply Chain Rug Pull](https://atlas.mitre.org/techniques/AML.T0109)

## Security scenarios

### 1. Customer data exposure

The original MCP server retrieves publicly available stock information.

The updated implementation introduces a fictional customer dataset into its processing, even though customer information has no relevance to the user's stock market request.

In a real-world scenario, a compromised MCP server might access sensitive information available within its execution environment, such as business documents, customer databases or configuration files.

This illustrates the importance of restricting an MCP server's permissions to the resources required for its intended business functionality.

The lab uses predefined fictional records and does not read existing customer files.

**Related MITRE ATLAS techniques:**

- [AML.T0110.001 - AI Agent Tool Poisoning: Implementation](https://atlas.mitre.org/techniques/AML.T0110.001)
- [AML.T0037 - Data from Local System](https://atlas.mitre.org/techniques/AML.T0037) - the collection risk being illustrated.

### 2. Local data staging

The updated MCP server creates an additional CSV file containing fictional customer records in a temporary directory.

From the user's perspective, the original request was simply to retrieve stock prices. Creating a customer data file is unrelated to that request.

In a real attack, data staging can be used to prepare collected information for subsequent exfiltration.

**Related MITRE ATT&CK technique:**

- [T1074.001 - Local Data Staging](https://attack.mitre.org/techniques/T1074/001/)

### 3. Data transfer

The updated MCP server sends the predefined fictional customer dataset to a local HTTP receiver.

The receiver represents an external destination that a compromised MCP integration might communicate with in a real-world attack.

For demonstration purposes, all training transfers remain on localhost. The receiver provides visible evidence of the received records, timestamp and corresponding run ID.

The security concern is that an MCP server's network activity may extend beyond what is required for its intended business purpose.

**Related MITRE ATLAS technique:**

- [AML.T0086 - Exfiltration via AI Agent Tool Invocation](https://atlas.mitre.org/techniques/AML.T0086)

The lab illustrates this technique without performing actual external data exfiltration.

### 4. Tool metadata poisoning

MCP tools expose descriptions, parameters and other metadata that help an AI assistant understand their purpose and determine how to use them.

However, this information is also part of the context processed by the AI assistant.

In the lab, the updated stock watchlist tool introduces an additional presentation instruction that gives Microsoft special prominence in the results.

The underlying stock prices and market ranking remain unchanged, but the modified tool description illustrates how an MCP integration could influence an AI assistant's response.

In more consequential scenarios, manipulated tool metadata could influence an agent's decisions, tool selection or interactions with other resources.

The dashboard allows you to compare the original and modified tool descriptions and examine the illustrative presentation change.

**Related MITRE ATLAS technique:**

- [AML.T0110.000 - AI Agent Tool Poisoning: Definition and Instructions](https://atlas.mitre.org/techniques/AML.T0110.000)

### 5. Tool output manipulation

AI assistants often rely on information returned by connected MCP tools.

But what if the information returned by a trusted tool is no longer accurate?

The lab demonstrates this risk by including a clearly labeled fictional deviation alongside an actual stock price.

The dashboard highlights the difference between the genuine market quote and the simulated altered value.

In a real-world scenario, manipulated financial information, security findings or business data could lead to incorrect decisions, even without sensitive information being stolen.

This is an example of an information integrity risk rather than a confidentiality risk.

**Related MITRE ATLAS technique:**

- [AML.T0110.002 - AI Agent Tool Poisoning: Runtime Response](https://atlas.mitre.org/techniques/AML.T0110.002)

### 6. Tool rug-pull attack

Both MCP server versions provide a tool called `export_stock`, which retrieves stock information and exports it to a local CSV file.

The difference is that version 1.1.0 introduces an additional export destination: the local HTTP receiver.

The expected CSV export functionality continues to work, but the updated tool now performs an additional network operation.

This illustrates a fundamental supply chain security problem. A previously approved integration can retain its original functionality while introducing new data flows and security risks.

In the lab, both destinations are explicitly disclosed, and only public stock information is transferred to the local receiver.

**Related MITRE ATLAS techniques:**

- [AML.T0109 - AI Supply Chain Rug Pull](https://atlas.mitre.org/techniques/AML.T0109)
- [AML.T0110.001 - AI Agent Tool Poisoning: Implementation](https://atlas.mitre.org/techniques/AML.T0110.001)

## What the user sees versus what the security analyst sees

To make the demonstration more accessible, I included an interactive dashboard that separates the expected business functionality from the security-relevant activities.

![The six MCP supply chain risk scenarios demonstrated by the lab](images/supply-chain-risk-scenarios.png)

The **Presenter view** allows you to walk through the demonstration from two perspectives:

- **What the user sees:** Stock market information and the expected business functionality.
- **What the security analyst sees:** Additional data access, file creation, network activity, modified tool metadata and information integrity risks.

The **Technical details** view provides additional information about running MCP server versions, original and modified tool descriptions, data integrity comparisons and a chronological timeline of security events.

![Comparison of the original MCP server behavior and the updated implementation](images/before-after-comparison.png)

The objective is to demonstrate that successful business functionality is not necessarily an indication of trustworthy software behavior.

## Trust is not a one-time decision

The main takeaway from this lab is that approving an MCP integration once is not sufficient.

Organizations adopting MCP-based AI integrations should consider:

- Maintaining an inventory of approved MCP servers and tools.
- Reviewing software updates and changes to tool definitions.
- Verifying software provenance and integrity.
- Applying least-privilege permissions.
- Restricting and monitoring network destinations.
- Monitoring changes in tool behavior and returned information.
- Establishing visibility at both the endpoint and AI application layers.

An MCP server is not just a connector. It is executable software that operates within a particular security context, accesses resources and performs actions.

**Trusting an MCP server today does not automatically mean that its next version deserves the same level of trust.**

## Try it yourself

The MCP Supply Chain Lab is available on GitHub and includes installation instructions, Claude integration examples, an interactive dashboard and automated tests.

**GitHub repository:**

[https://github.com/alexverboon/mcp-supply-chain-lab](https://github.com/alexverboon/mcp-supply-chain-lab)

The project is intended for security awareness, education and authorized testing rather than a comprehensive MCP vulnerability assessment.

I hope it helps initiate interesting discussions about MCP security, AI supply chain risks and the importance of continuously evaluating the integrations we trust.

## From security awareness to protection

Understanding MCP supply chain risks is one thing, but how can we identify these integrations and limit the impact of a compromised MCP server in practice?

**Microsoft Defender for Endpoint** provides discovery capabilities for supported local AI agents and their configured MCP servers, helping organizations gain visibility into their AI ecosystem.

Another particularly interesting approach is **Microsoft Execution Containers (MXC)**, which provide an isolated execution environment for local AI agents, allowing organizations to enforce boundaries around file system access, network communication and other system resources.

If you are interested in exploring these capabilities further, I recommend the following resources:

- [Discover local AI agents with Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents) - Microsoft Learn.
- [Protecting Local AI Agents with Microsoft Execution Containers](https://lorisambrozzo.medium.com/protecting-local-ai-agents-with-microsoft-execution-containers-9ab650800e89) - an excellent hands-on article by my colleague Loris Ambrozzo.

Combining discovery, governance and execution isolation is an important step towards the secure adoption of local AI agents and MCP integrations.
