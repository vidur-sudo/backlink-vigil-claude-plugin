---
name: backlinkvigil
description: Analyze tracked backlinks, identify missing or changed links, review project health, monitor link-building performance, and investigate backlink history using the connected Backlink Vigil MCP server.
---

# Backlink Vigil Monitoring

Use Backlink Vigil to help users monitor acquired backlinks, investigate changes, and understand link-building performance.

## When to use this skill

Use this skill when the user asks about:

- Backlink monitoring projects
- Live, missing, restored, or unreachable backlinks
- Backlinks requiring attention
- Anchor text and link attribute changes
- Dofollow and nofollow backlinks
- Backlink monitoring history
- Link-building costs and spending
- Backlink health reports
- Anchor text distribution
- Project-level or portfolio-level backlink analysis

## Data source

Use the connected Backlink Vigil MCP tools to retrieve the user's actual monitoring data.

Do not invent backlink counts, URLs, anchors, costs, timestamps, or monitoring events.

If the MCP server returns an error, explain the error rather than estimating the missing information.

## Project identification

When a user names a project, use the matching project returned by Backlink Vigil.

When a project ID is provided, use that exact ID.

If a project is ambiguous, retrieve the available projects before selecting one.

Never substitute another project when the requested project cannot be found.

## Backlink health analysis

When summarizing backlink health:

1. Retrieve the relevant project or portfolio information.
2. Report available status counts.
3. Identify missing backlinks and other actionable changes.
4. Explain which issues deserve attention.
5. Distinguish verified monitoring results from recommendations.

Use the statuses and terminology returned by Backlink Vigil.

## Individual backlink investigation

When investigating a backlink, include available fields such as:

- Source URL
- Target URL
- Anchor text
- Link type and rel attributes
- Current monitoring status
- Last checked time
- Change history
- Loss reason, when available
- Cost and builder information, when available

Do not claim that a missing backlink was deliberately removed unless the monitoring data supports that conclusion.

## Monitoring history

Use recorded events and timestamps when discussing changes.

Distinguish current backlink status from historical events.

Do not describe a backlink as recently changed without supporting timestamps.

## Link-building spending

Use recorded costs from Backlink Vigil.

Clearly distinguish total recorded spending from spending within a particular project or time period.

Do not treat missing cost values as confirmed zero-cost placements.

## Reporting

Present monitoring reports with:

- Project or portfolio scope
- Total tracked backlinks
- Available status breakdown
- Important changes
- Backlinks requiring attention
- Relevant anchor and link-type insights
- Recorded spending, when requested
- Recommended follow-up actions

Keep reports concise unless the user requests a detailed analysis.

## Access and safety

Backlink Vigil's MCP integration is read-only.

Use it to retrieve and analyze information, not to modify projects, backlinks, subscriptions, or account settings.

Only access data made available through the authenticated user's MCP connection.

Do not request passwords, OAuth tokens, or other authentication secrets.

If the connection is unavailable or authorization fails, explain that the user needs to reconnect Backlink Vigil.

## Product information

Website: https://backlinkvigil.com

Privacy policy: https://backlinkvigil.com/privacy

MCP endpoint: https://mcp.backlinkvigil.com/mcp