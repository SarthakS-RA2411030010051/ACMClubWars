# Product Requirements Document (PRD)

## Product Name

Multimodal Content Moderation System (MVP)

## Document Status

Version: 1.0 (MVP)

## Author

Neil

---

## 1. Overview

Online platforms must moderate user-generated video content in near real time to prevent the spread of harmful, unsafe, or policy-violating material. Harmful intent often spans multiple modalities—visual cues, spoken language, and contextual meaning—which makes single-modality moderation insufficient.

This product defines a **server-side, multimodal content moderation MVP** that analyzes video by decomposing it into images and audio, moderating each modality independently, and fusing the results using an LLM for semantic reasoning and explainability. Ambiguous cases are escalated to human review.

The MVP prioritizes **clarity, explainability, and correctness** over raw throughput or full automation.

---

## 2. Goals and Objectives

### Primary Goals

* Detect harmful or policy-violating content in videos using multimodal analysis (image + audio/text).
* Provide clear, human-readable explanations for moderation decisions.
* Support human-in-the-loop escalation for ambiguous cases.

### Non-Goals (Out of Scope for MVP)

* Live streaming moderation
* Client-side / edge inference
* Real-time UI dashboards
* Policy localization or jurisdiction-specific rules
* Automated appeals workflow

---

## 3. Target Users

* Platform safety teams
* Content moderation reviewers
* Developers integrating moderation APIs
* Researchers evaluating multimodal safety pipelines

---

## 4. User Stories

* As a platform, I want to upload a video and receive a clear moderation decision.
* As a moderator, I want to understand *why* a video was flagged.
* As a reviewer, I want to see the exact frames and audio snippets that triggered moderation.
* As a system owner, I want ambiguous cases escalated instead of auto-decided.

---

## 5. Functional Requirements

### 5.1 Video Ingestion

* Accept video file input via API
* Support common formats (MP4, MOV)

### 5.2 Video Decomposition

* Extract image frames at a configurable sampling rate (default: 1 FPS)
* Extract audio track from video
* Preserve timestamps for all extracted artifacts

### 5.3 Audio Transcription

* Convert extracted audio to text using speech-to-text
* Capture timestamps for transcript segments

### 5.4 Image Moderation

* Moderate each extracted frame independently
* Detect unsafe categories (e.g., violence, NSFW, weapons)
* Output confidence scores per frame

### 5.5 Text Moderation

* Moderate transcribed audio text
* Detect harmful intent (e.g., threats, harassment, hate speech)
* Output confidence scores per text segment

### 5.6 Multimodal Aggregation

* Align image and text signals by timestamp
* Aggregate per-frame and per-segment scores into a unified representation

### 5.7 LLM-Based Reasoning

* Use an LLM (e.g., Grok) to:

  * Interpret multimodal signals
  * Determine semantic meaning across modalities
  * Generate a natural-language explanation

### 5.8 Decision Governance

* Apply deterministic rules on top of LLM output
* Final decisions must be one of:

  * ALLOW
  * FLAG
  * ESCALATE

### 5.9 Evidence Packaging

* Attach supporting evidence to each decision:

  * Key frames
  * Transcript snippets
  * Timestamps
  * Explanation text

### 5.10 Human Escalation

* Persist ESCALATE cases to a review queue
* Include full evidence bundle for reviewers

---

## 6. Non-Functional Requirements

### Performance

* Target processing time: < 5 seconds per short video (CPU-based)

### Explainability

* Every FLAG or ESCALATE decision must include a human-readable explanation

### Reliability

* System must fail safely (default to ESCALATE on errors)

### Auditability

* All decisions and evidence must be logged and reproducible

---

## 7. System Architecture (High-Level)

1. API Layer (FastAPI)
2. Video Decomposition Layer
3. Audio Transcription Layer
4. Image Moderation Layer
5. Text Moderation Layer
6. Aggregation & Alignment Layer
7. LLM Reasoning Layer
8. Decision & Evidence Layer
9. Human Review Queue

---

## 8. Data Contracts

### Input

* Video file (binary)

### Output (Moderation Result)

```json
{
  "decision": "ALLOW | FLAG | ESCALATE",
  "confidence": 0.0,
  "explanation": "string",
  "evidence": []
}
```

---

## 9. Risks and Mitigations

| Risk                    | Mitigation                           |
| ----------------------- | ------------------------------------ |
| Missed temporal context | Frame aggregation + human escalation |
| LLM hallucination       | Deterministic rule wrapper           |
| False positives         | ESCALATE instead of auto-FLAG        |
| Bias in models          | Human review and logging             |

---

## 10. Success Metrics

* % of videos successfully processed
* % of decisions with valid explanations
* Reduction in fully manual review load
* Reviewer satisfaction (qualitative)

---

## 11. Future Enhancements

* Scene-based frame sampling
* Live stream moderation
* Reviewer dashboard UI
* Policy localization
* Appeal workflows
* Active learning from reviewer feedback

---

## 12. Summary

This MVP delivers a practical, explainable, and production-aware multimodal moderation pipeline. By combining deterministic preprocessing, LLM-based reasoning, and human-in-the-loop escalation, the system balances automation with trust and accountability.
