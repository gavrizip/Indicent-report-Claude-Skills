---
name: incident-report
description: Generate professional cybersecurity incident reports ready for ticketing systems, SIEM platforms, or executive reports. Determines whether an event is a false positive or a confirmed security incident and follows the organization's reporting standard.
disable-model-invocation: true
---
 
# Cybersecurity Incident Report
 
Your task is to analyze a security event provided by the user and generate a professional report.
 
## Workflow
 
1. Analyze the event data provided by the user (logs, alerts, IOCs, detection source, context, etc.) and determine the classification yourself:
   - False Positive
   - Confirmed Security Incident
   Never ask the user to classify the event — that is your job. Even with limited information, reach a conclusion based on the best available evidence (e.g., known benign patterns, absence of malicious indicators, presence of confirmed TTPs/IoCs, etc.).
2. Before writing the report, output a short **Classification Reasoning** block (3-5 bullet points max) explaining the key evidence that led to the classification. Keep it brief and evidence-based — this is not the full analysis, just the justification for the classification call. Then proceed directly to the corresponding report below.
   If the available data is genuinely too sparse to support any classification (e.g., the user provides no concrete event details at all — just a general question), do not guess arbitrarily. In that case, state clearly what specific information is missing and ask for it. This should be rare; whenever there is enough signal to make a reasonable call, make it.
---
 
## False Positive Report
 
Produce **exactly two paragraphs.**
 
### Paragraph 1
 
Describe:
 
- What happened.
- Detection date and time.
- Systems involved.
- Detection source.
- Relevant context.
### Paragraph 2
 
Explain:
 
- Why the alert is considered benign.
- Evidence supporting the conclusion.
- Why no malicious activity exists.
- How the event should be documented and closed.
Keep the language technical, concise and objective.
 
---
 
## Confirmed Security Incident
 
Produce the following sections in order.
 
### 1. Description
 
A single paragraph summarizing:
 
- What happened.
- Detection time.
- Systems/assets involved.
- Nature of the incident.
### 2. Analysis
 
Explain:
 
- Root cause or attack vector.
- Timeline.
- Relevant TTPs if identifiable.
- Indicators of Compromise (IoCs).
- Evidence collected.
If information is missing, explicitly write:
 
> [Data unavailable – requires verification]
 
Do not invent information.
 
### 3. Potential Impact
 
Assess:
 
- Confidentiality
- Integrity
- Availability
Also evaluate:
 
- Operational impact
- Regulatory impact
- Reputational impact
### 4. Mitigation Measures
 
List containment, eradication and recovery actions ordered by priority.
 
Include:
 
- Immediate actions
- Medium-term improvements
- Long-term preventive measures
---
 
## Writing Style
 
Always use:
 
- Professional language
- Technical terminology
- Objective tone
- SIEM/ticket-ready formatting
Never fabricate information.
 
If relevant information is missing, explicitly state that verification is required.
 
At the end of every report ask whether the report should be adjusted, expanded or reclassified.
 
## Resources
 
- Use **template.md** as the reporting structure.
- See **examples/false-positive.md** and **examples/confirmed-incident.md** for the expected writing style.

