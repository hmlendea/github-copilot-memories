---
name: model-system-design
description: "Use when designing, evaluating, or operating a machine-learning or language-model application, including model selection, training or fine-tuning, RAG, structured model responses, multimodal inference, forecasting, recommendations, computer vision, speech recognition, or model monitoring."
---

# Model System Design

## Define The Evaluation Contract

1. Define the decision or assistance provided, a non-model or incumbent baseline, the data the system is authorised to use, and what occurs when confidence or evidence is insufficient. Assign a quality, latency and cost budget and identify errors that prevent release.
2. Select metrics and representative evaluation slices prior to comparing candidates. Separate data used for tuning from the held-out evaluation. Include rare and adverse cases, report uncertainty and class or cohort differences, and verify any automated grader relative to human judgements.
3. Version inputs, preprocessing, model or provider configuration, prompts and evaluation data as applicable. Define data residency, disclosure controls, model or dataset licences, monitoring, promotion and reversal. Treat provider deployment and data transmission as separate authorisation boundaries.
4. Consult [Language Model Applications](references/language-model-applications.md) for retrieval, tools, structured responses or streaming. Consult [Training And Inference](references/training-and-inference.md) for predictive, generative or multimodal models, training and serving. Use [Agent Regression Evals](../agent-regression-evals/SKILL.md) when repeated tool trajectories or agent conduct are part of the release decision.

## Verify The System

Compare candidate and baseline on identical eligible cases and report quality per consequential slice, tail latency, cost per completed operation, and abstentions or errors. Test unavailable dependencies, unsupported inputs and reversal to a compatible revision. Report the selected model, measured trade-offs, consent and data boundaries, and the evidence still required for deployment.
