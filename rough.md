# MedGem Offline iPhone App Structure

## Product Goal
- Fully offline iPhone app for doctor-patient consultation using text + photo.
- Show top 3 suggested follow-up questions.
- Allow diagnosis only after at least 2 submissions.
- Keep looping with "Continue" for more questions and richer diagnosis.
- Use local RAG from patient history + clinical policy/guideline documents.

## Locked Model Stack (Compulsory)
- LLM inference: `MedGemma 1.5 4B` in `4-bit quantized` mode (compulsory).
- Vision encoder: `SigLIP` / MedSigLIP component in `FP16`.
- Runtime context policy: use `8k` input budget for mobile speed/stability.
- Note: model-native limit is larger, but app intentionally caps runtime context to 8k on iPhone.
- Embeddings: `all-MiniLM-L6-v2` (384-dim vectors).
- Vector DB/index: `FAISS` index (default: `IndexHNSWFlat` with cosine on normalized vectors).

## Updated Efficiency Notes (2026-ready, optional)
- Keep MedGemma compulsory, but use dynamic context:
  - Normal turns: 2k to 4k tokens.
  - Diagnose turns: up to 8k tokens.
- FAISS strategy by scale:
  - Small local data (<20k chunks): `IndexFlatIP` (exact, simplest).
  - Larger local data (20k+ chunks): `IndexHNSWFlat` (faster retrieval).
- Embedding upgrade options if you want better long-context retrieval:
  - `BAAI/bge-small-en-v1.5` (384-dim, still lightweight).
  - `Alibaba-NLP/gte-modernbert-base` (8192 max length, heavier than MiniLM).

## Architecture (Layers)
1. UI Layer (SwiftUI screens/components).
2. Domain Layer (business rules and app workflow).
3. Data Layer (SwiftData entities + repository APIs).
4. ML Layer (vision-text inference, suggestion generation, diagnosis generation).
5. RAG Layer (local embedding, vector retrieval, prompt assembly).

## Suggested Project Structure
```text
MedGem/
  App/
    MedGemApp.swift
    RootView.swift

  Features/
    Intake/
      PatientIdentityView.swift
      PatientIdentityViewModel.swift
    Consultation/
      ConsultationView.swift
      ConsultationViewModel.swift
      SuggestionChipsView.swift
      QuestionAnswerSheetView.swift
      ComposerBarView.swift
      SubmissionCardView.swift
    Diagnosis/
      DiagnosisView.swift
      DiagnosisViewModel.swift

  Data/
    Models/
      Patient.swift
      Encounter.swift
      Submission.swift
      QAItem.swift
      DiagnosisResult.swift
      PolicyChunk.swift
    Repositories/
      PatientRepository.swift
      EncounterRepository.swift
      PolicyRepository.swift
    Persistence/
      SwiftDataStack.swift
      JSONExportService.swift

  ML/
    InferenceEngine.swift
    SuggestionEngine.swift
    DiagnosisEngine.swift
    EmbeddingEngine.swift

  RAG/
    VectorIndex.swift
    Retriever.swift
    PromptBuilder.swift

  Services/
    CameraService.swift
    ImageStore.swift
    TimestampService.swift

  Shared/
    AppState.swift
    Constants.swift
    Errors.swift
```

## Core Data Models
```json
{
  "patient": {
    "id": "uuid",
    "name": "string",
    "createdAt": "iso8601",
    "updatedAt": "iso8601"
  },
  "encounter": {
    "id": "uuid",
    "patientId": "uuid",
    "status": "active|closed",
    "createdAt": "iso8601",
    "updatedAt": "iso8601",
    "submissions": []
  },
  "submission": {
    "id": "uuid",
    "encounterId": "uuid",
    "turnNumber": 1,
    "doctorText": "string",
    "patientReply": "string",
    "imagePath": "local-file-path-or-null",
    "qaItems": [
      {
        "question": "string",
        "answer": "string"
      }
    ],
    "createdAt": "iso8601"
  },
  "diagnosisResult": {
    "id": "uuid",
    "encounterId": "uuid",
    "summary": "string",
    "confidence": 0.0,
    "recommendations": ["string"],
    "createdAt": "iso8601"
  }
}
```

## Consultation Flow (Your Required Behavior)
1. Doctor starts with "Who are you?".
2. Patient says name.
3. App searches local DB for existing patient history.
4. If history exists, show top 3 suggested questions above composer.
5. If history does not exist, skip suggestions on first turn and let patient describe problem.
6. Doctor can type text and optionally attach photo (chat-style composer).
7. Doctor can tap any suggestion chip to open small answer field and save Q/A item.
8. Doctor can add multiple Q/A items before final submit.
9. Submit saves one `Submission`.
10. Diagnose button appears only when `submissionCount >= 2`.
11. Diagnose generates on-device result and displays it.
12. Doctor can accept diagnosis or tap Continue.
13. Continue triggers next 3 suggested questions and allows more submissions.

## Business Rules
- `canDiagnose = encounter.submissions.count >= 2`
- `showSuggestions = hasPatientHistory || encounter.submissions.count > 0`
- Each submit must persist text/photo/qa items as one atomic submission record.
- Diagnosis history must be versioned per encounter (do not overwrite older diagnosis outputs).

## Inference Runtime Pipeline
1. Input capture:
   - Doctor text + optional patient image.
2. Vision-text encoding:
   - Image encoded through MedGemma's SigLIP component (FP16).
   - Text + vision tokens merged into MedGemma prompt.
3. Retrieval stage:
   - Query built from latest turn.
   - Embeddings generated with `all-MiniLM-L6-v2`.
   - Retrieve context from FAISS (`topKHistory`, `topKPolicy`).
4. Prompt assembly:
   - System policy + retrieved chunks + latest encounter timeline.
   - Enforce JSON schema output for suggestions/diagnosis.
5. Generation:
   - MedGemma 4B 4-bit runs on-device with 8k context budget.
6. Post-processing:
   - Validate schema.
   - Save generation + evidence chunk IDs for traceability.

## Offline RAG Plan
1. Build embeddings for:
   - Past submissions of this patient.
   - Policy/guideline chunks stored locally.
2. On each suggestion/diagnosis request:
   - Retrieve top-k patient-history chunks.
   - Retrieve top-k policy chunks.
   - Merge with latest encounter context.
3. Send the assembled prompt to on-device model.
4. Force structured output:
   - Suggestions: exact 3 question strings.
   - Diagnosis: summary + confidence + recommendations.

## Storage Format
- Primary: SwiftData (fast local query + relationships).
- Secondary export: JSON file per encounter for portability/audit.
- Optional reporting export: CSV for analytics/dashboard import.

## MVP Milestones
1. Build patient lookup + local encounter/submission save.
2. Build consultation chat UI with photo attachment + suggestion chips + answer sheet.
3. Implement diagnosis gating (>=2 submissions) and diagnosis panel.
4. Add local RAG retrieval from patient history + policy chunks.
5. Add JSON/CSV export and test with airplane mode only.
