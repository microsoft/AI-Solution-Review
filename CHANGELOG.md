# Changelog

New versions of the Agent Review Center managed solution, newest first. Download any version from
[Releases](https://github.com/microsoft/AI-Solution-Review/releases). To upgrade, see
[Upgrade to a new version](guides/install.md#upgrade-to-a-new-version).

## 20261201.9

- **File:** `AgentReviewCenter_20261201.9_managed.zip` (2.0 MB)
- **SHA-256:** `795AD6AE761A04A9A63E6316FFA96ADFF6867D05318D1EA641FEE0272E06A9BE`

Updated the managed solution package to version `20261201.9`. For manual installation or upgrade,
follow the [install guide](guides/install.md).

- **Connections:** Agent Review Center now uses each person's own Microsoft Dataverse and Agents
  connections. The first time someone opens it, Power Apps asks them to allow these connections;
  select **Allow**. This fixes the app not starting after an import without connections.
- **Setup:** **Set up agent review** in the readiness checklist now connects the Agents connection
  correctly.
- **Installer removed:** the Copilot Agent Kit Installer app is no longer included, so data policies
  no longer need to allow the Power Automate Management connector.
- **Analyze conversations:** from a review result, run analysis prompts (such as PII and sentiment)
  on the agent's conversations. This uses Copilot Credits.
- **When the review workflow can't run:** for Copilot Studio agents, if the workflow is off, doesn't
  start, or fails, the review now completes with the static checks, is marked **Partial**, and shows
  the reason. Before, the review failed.
- **Copilot agents without skills:** agents that have instructions but no skills now get the
  instruction checks.
- Fixes to custom rule evidence and to a knowledge source check.

When you upgrade, your reviews and custom rules stay in place. People who already allowed the
connections aren't asked again.

## 20261125.2

- **File:** `AgentReviewCenter_20261125.2_managed.zip` (2.0 MB)
- **SHA-256:** `2ACFE0435D5BBD67F29A34DB4A49ECE42316929C2877197F36B4B5C4E0938243`

Updated the managed solution package to version `20261125.2` and the website's alternative ZIP
downloads to match. Microsoft Marketplace remains the primary installation route.
For manual installation or upgrade, follow the [install guide](guides/install.md).

## 20261119.2

- **File:** `AgentReviewCenter_20261119.2_managed.zip` (2.0 MB)
- **SHA-256:** `EC4AD5B5ECC1835D18AA54AD08577EA56303D3EE368BB90E64B06F6031186DA1`

Updated the managed solution package to version `20261119.2` and the website's alternative ZIP
downloads to match. Microsoft Marketplace remains the primary installation route.
For manual installation or upgrade, follow the [install guide](guides/install.md).

## 20261104.2

- **File:** `AgentReviewCenter_20261104.2_managed.zip` (1.6 MB)
- **SHA-256:** `A84181F51409214B72705DCF27C8879B243F4875BF4006620BBD1A4A3D393448`

Updated the managed solution package to version `20261104.2`. The website now offers the package
as an alternative download, while Microsoft Marketplace remains the primary installation route.
For manual installation or upgrade, follow the [install guide](guides/install.md).

## 20261016.1

- **File:** `AgentReviewCenter_20261016.1_managed.zip` (1.6 MB)
- **SHA-256:** `DBBF03DCCC2F4F6E208D5BFF70C2260A13E11AC2F74B6CE2AE07DD9673BB364B`

First public release of the Agent Review Center as a standalone managed solution.

- **Review three kinds of asset** — Copilot Studio agents in your environment, and declarative agents
  and skills uploaded as files.
- **Scored results** — a grade and rolled-up score across every agent in a review, with per-agent
  scores and a risk-ranked findings list that cites its sources.
- **Architecture map** — the components of an agent and the relationships between them, as a map or
  an accessible list.
- **Runtime analysis** — errors, latency, and knowledge usage from your agents' conversation
  transcripts, over a date range you choose.
- **Agent Debugger** — one conversation step by step, with execution flow, agent insights, a
  performance timeline, and estimated Copilot Credits.
- **Snapshots and progress** — review again to create a new snapshot and track the score over time.
- **Reports** — download results as PDF or JSON.
- **Setup** — a one-time setup app and an in-app readiness checklist.

Requires the [prerequisites](guides/prerequisites.md). Install with the
[install guide](guides/install.md).
