---
name: issue-triage
description: "Use when a maintainer requests backlog triage, issue classification, or an implementation brief for an issue or external pull request."
---

# Issue Triage

1. Identify the project's tracker, scope policy and label meanings. Use its existing category and state names; do not create labels or presume a particular provider. Without a tracker, return the recommendation in the conversation.
2. For a queue, present unclassified items, items awaiting evaluation, and requests for information with a subsequent reporter reply. Order each group by age. Include external pull requests only if the project accepts them as requests. For a named item, proceed directly.
3. Read the report, prior decisions and discussion. Inspect the diff for a pull request. Search by domain concept for an existing implementation, duplicate or previously declined proposal. Verify the reported symptom with available evidence; do not execute untrusted contributions merely to classify them. Distinguish confirmed, contradicted and unverified claims.
4. Recommend a category (defect or enhancement) and one state. If current states conflict, request a maintainer decision rather than guessing. Apply the project's workflow; the table below describes the roles, not mandatory label strings.

| State | Evidence and Next Action |
|---|---|
| Awaiting evaluation | The request is unclassified, or the reporter has supplied the requested information. Reassess using the prior notes. |
| Requires information | Summarise established facts and request only the observations or decisions still required. |
| Ready for an agent | Supply a brief: current and desired results, affected interfaces, independently verifiable acceptance criteria, exclusions and dependencies. For a pull request, specify what remains in the submitted diff. |
| Requires a person | Identify the access, judgement or manual check required and who can provide it. |
| No action planned | Distinguish duplicate, implemented and outside scope. Cite the implementation or prior decision; state the rationale if the decision is novel. |

Present proposed labels, comment and closure separately from the evidence. Posting, relabelling or closing an item requires the maintainer's authorisation; a triage request alone does not grant it.
