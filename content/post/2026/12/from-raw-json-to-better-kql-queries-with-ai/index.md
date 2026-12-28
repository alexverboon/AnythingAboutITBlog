---
title: "From Raw JSON to Better KQL Queries with AI"
layout: "post"
date: 2026-12-28T11:54:03Z
slug: "from-raw-json-to-better-kql-queries-with-ai"
aliases:
  - "/2026/12/from-raw-json-to-better-kql-queries-with-ai/"
description: "Explore unfamiliar Defender XDR and Sentinel telemetry by converting KQL results to JSON and using AI to understand event variants and build better queries."
author: "Alex Verboon"
categories:
  - 'Security'
tags:
  - 'Defender XDR'
  - 'Microsoft Sentinel'
  - 'KQL'
  - 'AI'
---

When exploring new telemetry in Microsoft Defender XDR or Microsoft Sentinel, one of the challenges is understanding the underlying data model. While table schemas provide a good starting point, valuable information is often hidden within dynamic columns containing nested JSON structures.

Not every event necessarily contains the same properties. Depending on the action type, workload or operation, the structure, data types and availability of properties can vary.

Understanding these variations is important when developing reliable hunting queries, audit reports and detection rules. Relying on a single sample event could result in overlooking relevant properties or creating queries that do not properly handle all event variants.

Here is a simple approach I use in combination with AI.

## Step 1 – Discover interesting action types

I typically start by exploring the available action types.

```kusto
CloudAppEvents
| summarize EventCount = count() by ActionType
| order by EventCount desc
```

In this example, I identified several interesting action types related to automation rule changes in Microsoft Defender XDR.

## Step 2 – Explore the raw data

Rather than immediately trying to extract individual properties, I retrieve the relevant events and convert the complete query results into a single JSON output.

```kusto
CloudAppEvents
| where ActionType startswith "AutomationRule"
| summarize RawJSON = tostring(make_list(pack_all()))
| project RawJSON
```

The last two lines can be appended to almost any KQL query to convert its results into JSON.

Here's what each function does:

- `pack_all()` – Converts all columns of each result row into a dynamic property bag.
- `make_list()` – Combines these property bags into a single array.
- `tostring()` – Converts the dynamic array into a JSON string.
- `project RawJSON` – Returns only the resulting JSON column.

This produces a single result containing the collected events, including their nested JSON structures.

### Copying the raw JSON output

After executing the query in Microsoft Defender XDR Advanced Hunting:

1. Navigate to the **Results** pane.
2. Right-click the value in the **RawJSON** column.
3. Select **Copy value to clipboard**.
4. Paste the copied JSON into your AI assistant.

![Copy value to clipboard option for the RawJSON result](images/queryrawjsoncopy.png)

Although Advanced Hunting displays a truncated preview of the JSON string, the **Copy value to clipboard** option allows you to copy the underlying cell value without having to expand or export individual records.

Make sure to include representative events for the different action types rather than relying on a single record. For larger datasets, limit the time range or collect representative samples to avoid excessively large JSON outputs and potential result-size limitations.

## Step 3 – Use AI to explore the data model

I then provide the AI assistant with both the initial KQL query and the resulting JSON output. This gives the AI additional context about the telemetry I am exploring and the actual properties and values available.

Here is an example prompt:

> Below is a KQL query I used to explore telemetry in Microsoft Defender XDR, followed by the query results in JSON format.
>
> Analyze the JSON output and:
>
> - Identify relevant properties, data types and nested JSON structures.
> - Identify differences in properties across the various action types.
> - Highlight missing, optional or inconsistent properties.
> - Identify valuable information within dynamic columns.
> - Create a KQL audit query that extracts the relevant information into dedicated columns and handles the observed event variants.
> - Optimize the query for performance in Microsoft Defender XDR Advanced Hunting.
> - Use only properties supported by the provided sample data and highlight any assumptions or limitations.
>
> **Initial KQL query:**
>
> [Paste KQL query here]
>
> **Raw JSON output:**
>
> [Paste RawJSON output here]

In my automation rule example, this approach helped identify relevant properties within `RawEventData` and develop a single audit query covering the following operations:

- AutomationRuleCreated
- AutomationRuleEdited
- AutomationRuleEnabled
- AutomationRuleDisabled
- AutomationRuleRemoved

![Automation rule audit query showing the result count and query performance](images/queryperformance.png)

## Step 4 – Validate and optimize the query

The AI-generated query is a starting point. I then validate the results against the original telemetry, check whether the different event variants are handled correctly, and evaluate query performance in Advanced Hunting.

Interestingly, while testing this particular query, an alternative query proposed by AI that was theoretically more optimized actually performed slower than the original version.

This is a good reminder that measuring actual query performance remains important.

## Conclusion

Converting KQL query results into JSON is a simple but effective technique for exploring unfamiliar telemetry, understanding complex data structures and discovering properties that might otherwise be overlooked.

Providing AI with actual event data, rather than only a table name or schema, gives it a much better foundation for generating relevant and reliable KQL queries.

The entire workflow is straightforward:

1. Discover interesting telemetry.
2. Convert the query results into JSON.
3. Provide the original query and JSON output to AI.
4. Generate, validate and optimize the KQL query.

Remember that the analysis is limited to the events included in your sample. Always sanitize sensitive information before sharing raw telemetry with an AI service.

**Example KQL query:** [Microsoft Defender XDR – Automation Rule Changes](https://github.com/alexverboon/Hunting-Queries-Detection-Rules/blob/main/Defender%20XDR/MXDR-AutomationRuleChanges.md)
