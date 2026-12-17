# 13 Face Recognition for Attendance (with Liveness)

Use case: staff attendance by face recognition. A general vision LLM is not a biometric matcher and should not make identity decisions.

## 1. Problem framing

1:N identification of an employee at a branch device against the enrolled staff gallery (roughly the bank's headcount), plus **presentation attack detection** (photo, screen replay, mask, deepfake injection). Decision must be fast on edge devices and auditable.

## 2. SOTA summary

Margin-based face embedding models (ArcFace, AdaFace and successors) remain the core. Top NIST FRTE 1:N algorithms report FNIR about 0.15% at FPIR 0.001 on galleries over 10 million; errors keep falling (about 1.3-1.5x in three years, 3x for large yaw). IJB-C is near saturated; robustness to corruptions and appearance changes (OODFace) is the open problem. Face anti-spoofing research now targets cross-dataset generalisation and deepfake / injection attacks; certification (ISO/IEC 30107-3, iBeta) is the practical bar.

## 3. Recommended approach

1. Buy or license a NIST-FRTE-listed engine with ISO 30107-3 certified liveness, or use open AdaFace/ArcFace models with a certified PAD module. Do not build biometric matching from a VLM.
2. Gallery size is small (tens of thousands), so 1:N accuracy is not the risk; liveness and lighting are.
3. Templates encrypted, on-prem; enrolment with consent.

## 4. Papers and evaluations

| Year | Item | Key point | Tag |
|---|---|---|---|
| 2026 | NIST FRTE 1:1 results, updated 2026-03-30, [NIST](https://pages.nist.gov/frvt/html/frvt11.html) | Current vendor rankings incl. demographic differentials | [V] |
| 2025 | Kim, Jain, Liu, "50 Years of Automated Face Recognition", [arXiv 2505.24247](https://arxiv.org/abs/2505.24247) | Top FRTE 1:N FNIR 0.15% at FPIR 0.001, gallery 10M+ | [V] |
| 2025 | Klare, NIST IFPC 2025 presentation, [PDF](https://pages.nist.gov/ifpc/2025/presentations/37.pdf) | Error trend over three years | [V] |
| 2025 | Deep learning models for robust facial liveness detection, [arXiv 2508.09094](https://arxiv.org/abs/2508.09094) | Targets deepfake and AI spoofing; multi-dataset training | [V] |
| 2025 | Face anti-spoofing survey, [Applied Sciences 15(12) 6891](https://www.mdpi.com/2076-3417/15/12/6891) | Review of deep FAS | [V] |
| 2024 | OODFace robustness benchmark, [arXiv 2412.02479](https://arxiv.org/abs/2412.02479) | 19 open models + 3 APIs still vulnerable | [V] |
| 2024 | AttackNet liveness CNN, [arXiv 2402.03769](https://arxiv.org/abs/2402.03769) | Tailored CNN for PAD | [V] |
| 2022 | AdaFace, [arXiv 2204.00964](https://arxiv.org/abs/2204.00964) | Quality-adaptive margin | [F] |
| 2019 | ArcFace, [arXiv 1801.07698](https://arxiv.org/abs/1801.07698) | Standard embedding loss | [F] |

## 5. Case studies

- Pakistan context: AI for secure digital identity in Pakistani banking, [Biometric Update](https://www.biometricupdate.com/202403/ai-for-secure-digital-identity-revolutionizing-banking-in-pakistan) [V].

## 6. POC metrics

FNIR at fixed FPIR on in-house staff, APCER / BPCER for liveness, time per verification, performance across lighting and headwear.

## 7. Risks and open questions

- Biometric data protection and consent; SBP / PECA requirements to confirm.
- Existing HR attendance system and devices.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
