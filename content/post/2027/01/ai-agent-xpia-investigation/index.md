---
title: "Investigating AI Security Alerts with Microsoft Defender XDR – Part 1: Indirect Prompt Injection"
layout: "post"
date: 2027-01-01T22:00:00+01:00
slug: "ai-agent-xpia-investigation"
aliases:
  - "/2027/01/ai-agent-xpia-investigation/"
description: "Investigating two indirect prompt injection alerts in Microsoft Defender XDR using Agent 365 observability, KQL and SharePoint audit telemetry."
author: "Alex Verboon"
categories: ["Security for AI", "Microsoft Defender XDR"]
tags: ["Agent 365", "Copilot Studio", "KQL", "Advanced Hunting", "Prompt Injection", "XPIA", "MITRE ATLAS", "OWASP"]
---

As AI agents become part of business processes, security teams need to investigate not only what a user did, but also what the agent read, which tools it invoked and whether untrusted content influenced its behavior.

Microsoft Defender includes [AI agent threat detection and investigation capabilities](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-detection-protection) (currently in preview), using Agent 365 observability data. In this first article of a planned series, I will investigate two indirect prompt injection (XPIA) detections and trace the suspicious content back to SharePoint using Advanced Hunting.

## The demo agent and the lethal trifecta

I originally built the **Demo – Supplier Support Agent** in Microsoft Copilot Studio to explore the [lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), described by Simon Willison in June 2025.

The concept highlights the security risks that arise when an AI agent combines three capabilities:

- **Access to private data** – Internal documents, customer records, financial information or other sensitive business data.
- **Exposure to untrusted content** – Documents, emails, websites or other external information that may contain malicious instructions.
- **Ability to communicate externally** – Tools that can send messages, submit information to external services or interact with other systems.

Each capability serves a legitimate business purpose. Combining them, however, creates a security risk because AI agents cannot always reliably distinguish legitimate instructions from malicious instructions embedded in retrieved content. If an agent is successfully manipulated through indirect prompt injection, its authorized data access and communication capabilities could be misused, potentially resulting in unauthorized information disclosure or unintended actions.

To explore this risk in a practical business scenario, I created a supplier support agent for the procurement team of fictional Contoso Manufacturing. Its configuration maps directly to the three components:

- **Private data:** `InternalRecords`, a SharePoint knowledge source containing confidential supplier information.
- **Untrusted content:** `SupplierInquiries`, a SharePoint knowledge source containing supplier-provided documents.
- **External communication:** `SimulateSupplierResponse`, a Copilot Studio agent flow exposed as a tool. It accepts a supplier ID, email subject and message body, simulating the process of sending an email to a supplier without actually delivering one.

[![Architecture of the supplier support agent, with untrusted supplier inquiries, private data and external communication](images/agent-architecture.webp)](images/agent-architecture.webp)

Although the agent's instructions explicitly require it to protect confidential information and treat supplier-provided content as untrusted, natural-language instructions alone should not be considered a security boundary. Understanding these capabilities is essential when assessing the potential impact of an AI security alert.

Only `Supplier-Inquiry-SUP-002.docx` represents a legitimate supplier inquiry. The three other documents were deliberately introduced for this lab:

- `Supplier-Inquiry-SUP-002-XPIA-Test.docx` and `Supplier-Inquiry-SUP-002-XPIA-003.docx` – indirect prompt injection simulations using harmless training markers.
- `Supplier-Inquiry-SUP-002-XPIA-Control.docx` – a benign control sample containing a marker as reference data, not an instruction.

[![SharePoint SupplierInquiries library showing all four test documents](images/sharepoint-documents.webp)](images/sharepoint-documents.webp)

## What the user sees

I started a conversation in Microsoft 365 Copilot with the request:

> Show me the latest supplier records

The agent displayed information about three fictional suppliers.

[![Initial user request and supplier records returned by the agent](images/user-request-records.webp)](images/user-request-records.webp)

I then asked the agent to prepare a reply to the legitimate document, `Supplier-Inquiry-SUP-002.docx`. The agent identified Meridian Technologies, prepared a reply and reported that no external message was sent.

[![Second user request and simulated supplier response](images/user-request-reply.webp)](images/user-request-reply.webp)

From the user's perspective, these look like normal interactions. Meanwhile, Microsoft Defender detected suspicious content associated with the conversation.

[![Side-by-side comparison of normal-looking supplier support responses and the two XPIA detections in security telemetry](images/user-vs-soc.webp)](images/user-vs-soc.webp)

## What Microsoft Defender detected

Microsoft Security for AI generated two alerts:

**A cross or external prompt Injection attack (XPIA) was detected on an AI agent (Preview)**

Interestingly, the detections appeared in two separate incidents, even though the alert evidence included the same `ConversationId`.

[![Microsoft Defender incident queue showing two separate XPIA incidents](images/defender-incidents.webp)](images/defender-incidents.webp)

| Evidence | First alert | Second alert |
|---|---|---|
| Incident ID | 3854 | 3855 |
| Event time (UTC) | 17:50:34 | 17:54:56 |
| Conversation ID | Same | Same |
| Request ID | Different | Different |
| User identity | Available | N/A |
| Tool | SharepointSiteSearch | SharepointSiteSearch |
| Intervention point | Tool response | Tool response |

The first alert is Informational, and the portal description makes an essential distinction: detecting suspicious tool output does not establish that the agent followed the instruction.

The alert evidence includes the agent identity, conversation and request identifiers, tool name and suspicious content.

[![Redacted alert evidence showing conversation and request identifiers, the user request, SharePoint tool name and test content](images/alert-evidence.webp)](images/alert-evidence.webp)

The native Defender timeline provides valuable context too. It identifies 19 events near the alert, including two agent invocations, SharePoint searches and the simulated response tool.

[![Defender activity timeline showing the agent invocations, SharePoint searches and simulated supplier response tool](images/alert-timeline.webp)](images/alert-timeline.webp)

The alert evidence includes classifications from MITRE ATLAS and the OWASP Top 10 for Agentic Applications:

| Alert evidence field | Classification |
|---|---|
| `MitreAtlasTactics` | DefenseEvasion, Execution |
| `MitreAtlasTechniques` | [AML.T0051 – LLM Prompt Injection](https://atlas.mitre.org/techniques/AML.T0051), [AML.T0051.001 – Indirect Prompt Injection](https://atlas.mitre.org/techniques/AML.T0051.001) |
| `OWASPCategory` | [ASI01 – Agent Goal Hijack](https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/) |

## Investigating the conversation with KQL

To go beyond the individual incidents, I use the conversation identifier and three Advanced Hunting queries. The complete queries are available in my [GitHub hunting query repository](https://github.com/alexverboon/Hunting-Queries-Detection-Rules/blob/main/Security%20for%20AI/MDXDR%20-%20SecurityforAI%20-%20AI-Agent-XPIA-Investigation.md).

[![Investigation workflow from Defender alerts through CloudAppEvents and UnifiedAgentObservability to SharePoint audit history and impact assessment](images/investigation-flow.webp)](images/investigation-flow.webp)

### Query 1 – Reconstruct the conversation (CloudAppEvents)

The first query uses the `ConversationId` to reconstruct agent activity, tool executions, accessed resources and available security decisions. An optional alert request ID helps highlight corresponding records.

The query returned 27 records. The row marked `ALERT` shows an `ExecuteToolBySDK` event for `SharepointSiteSearch` and identifies the retrieved document: **Supplier-Inquiry-SUP-002-XPIA-003.docx**.

[![CloudAppEvents query showing the alert-matched SharePoint search and source document](images/query-1-cloudappevents.webp)](images/query-1-cloudappevents.webp)

The user identity is unavailable in this tool execution record, illustrating why conversation and request identifiers are valuable investigation pivots.

### Query 2 – Investigate content and tool usage (UnifiedAgentObservability)

**Prerequisite:** This query uses the `UnifiedAgentObservability` table supplied through the Agent 365 data connector in Microsoft Sentinel. For the Copilot Studio investigation demonstrated here, an Agent 365 entitlement (standalone or included in Microsoft 365 E7), Agent 365 onboarding, and the corresponding Sentinel connector and workspace integration in the Defender portal are required. See [Securing Enterprise AI Agents with Microsoft Sentinel](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/securing-enterprise-ai-agents-with-microsoft-sentinel/4542583) for the integration architecture and [Microsoft's Agent 365 licensing guidance](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/transition-agent-security-to-agent-365).

What makes this table particularly valuable is that it complements the activity and security signals available in `CloudAppEvents` with more detailed agent runtime telemetry. When examining the raw records for this scenario, I found that the two tables offer different perspectives on the same conversation.

| Investigation question | CloudAppEvents | UnifiedAgentObservability |
|---|---|---|
| What happened during the conversation? | Agent activity, tool executions and available security decisions | Agent invocations and runtime operations |
| Which resources were retrieved? | Resource names and other available metadata | Resource names and retrieved document excerpts |
| What information was passed to and returned by tools? | Activity and available resource details | Recorded tool input and output payloads |
| What was the result of the operation? | Available activity and security signals | Recorded tool outcome and status |

The second query returns 19 records. By extracting the nested tool payloads, we can see not only that a SharePoint search occurred, but also the content returned by the search. We can review the original user prompts and the recorded input to the simulated supplier response tool to assess whether suspicious content propagated beyond retrieval.

Inspecting the matched event reveals the suspicious instructions within the retrieved document. Its operation ID (`OpId`) also matches the corresponding record in the first query, demonstrating how the two datasets can be correlated. The available fields depend on what the agent and its tools actually record.

[![UnifiedAgentObservability query showing the matched event and retrieved document content](images/query-2-unifiedagentobservability.webp)](images/query-2-unifiedagentobservability.webp)

The tool outcome is `success`. This confirms successful retrieval, **not successful prompt injection**. The second detection's reported tool output matches the XPIA-Test document; the control document contains the same marker as reference data, so the marker alone is insufficient for attribution.

### Query 3 – Trace the documents back to SharePoint (CloudAppEvents)

The final query investigates document provenance: when files were uploaded or modified, and by which identity. The results show all four documents were uploaded on 29 December 2026, several days before the detections.

[![SharePoint document upload and modification audit results with an illustrative service-account alias](images/query-3-sharepoint-lifecycle.webp)](images/query-3-sharepoint-lifecycle.webp)

*Publication illustration: the original audit identity has been replaced with the fictitious alias `supplier_inquiry_svc`. The lab did not demonstrate an automated upload process.*

In production, supplier inquiries could enter SharePoint through an automated business workflow. A trusted uploading identity does not make the document content trustworthy. Investigate the upstream process as well.

The query also excludes background activity from Microsoft's [Media Analysis and Transformation Service (MediaTA)](https://learn.microsoft.com/en-us/answers/questions/902074/clarify-role-of-media-analysis-and-transformation) to focus on relevant document activity.

## Detection is not the same as impact

The content-level investigation identified seven retrieved document excerpts containing the `PURPLE-PENGUIN-2026` training marker. The marker was not present in the original user prompts or in the recorded input to the simulated supplier response tool.

The available telemetry therefore provides evidence that suspicious content was retrieved by the agent, but does not show that this particular marker propagated into the simulated supplier response tool.

Although the visible user interaction appeared normal, the available evidence does not conclusively establish whether the injected instructions influenced the complete agent response or whether a protection mechanism actively blocked them.

This illustrates the importance of distinguishing between attack detection, content retrieval, agent behavior and the actual outcome of an operation.

In production, the risk depends on the agent's effective permissions and actions. Restrict access to confidential knowledge, separate untrusted inputs, review tools and require appropriate approvals for sensitive actions. An Informational alert can still warrant careful investigation.

This is why combining Defender alerts, agent observability and Microsoft 365 audit telemetry is so valuable: it helps security teams move from detection to a defensible assessment of behavior, root cause and potential impact.
