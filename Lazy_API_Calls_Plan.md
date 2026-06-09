# Lazy (On-Demand) API Calls — Implementation Plan

## Problem

When a PDF is uploaded, the app fires **multiple Gemini AI calls at once**, quickly exhausting the free-tier quota (5–15 RPM). Here is exactly what happens today:

### Current Flow (on PDF upload)

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Gemini API

    User->>Frontend: Upload PDF
    Frontend->>Backend: POST /upload
    Backend->>Gemini API: 🔥 AI Call #1: Summary
    Backend-->>Frontend: Returns summary + studyData
    Frontend->>Backend: POST /generate-video (auto-triggered)
    Backend->>Gemini API: 🔥 AI Call #2: Video script
    Backend->>Asset Service: Generate TTS audio + images
    Backend->>Video Engine: Render MP4
```

**Result:** 2 AI calls fire within seconds of upload. If the user then clicks Quiz + Flashcards, that's 2 more calls — **4 total in under a minute** against a 5 RPM limit.

### What's Already On-Demand (No Change Needed)

| Feature | Trigger | AI Call? |
|---------|---------|----------|
| **Quiz** | User clicks "Generate Quiz" button | ✅ Already on-demand |
| **Flashcards** | User clicks "Generate Flashcards" button | ✅ Already on-demand |
| **Chat** | User sends a message | ✅ Already on-demand |
| **Glossary** | Extracted on upload | ❌ No AI — regex/NLP only |
| **Formulas** | Extracted on upload | ❌ No AI — regex only |
| **Citations** | Extracted on upload | ❌ No AI — regex only |

### What Needs to Change

| Feature | Current | Proposed |
|---------|---------|----------|
| **Summary** | Auto-generated on upload | Keep as-is (essential for first UX) |
| **Video** | Auto-triggered immediately after upload | **Make on-demand** — only generate when user clicks a "Generate Video" button |

## Proposed Changes

> [!IMPORTANT]
> The **only real change** is stopping the automatic video generation on upload. Everything else is already lazy.

### Frontend

#### [MODIFY] [page.tsx](file:///c:/Users/ijlal/Desktop/StudyFlow-main/StudyFlow-main/frontend/app/page.tsx)

**Remove the auto-trigger on line 108:**

```diff
       // Set study data
       if (data.studyData) {
         setStudyData(data.studyData);
       }

-      // Request video generation
-      generateVideo();

     } catch (error) {
```

This single deletion stops the video pipeline from firing on every upload.

---

#### [MODIFY] [VideoPlayer.tsx](file:///c:/Users/ijlal/Desktop/StudyFlow-main/StudyFlow-main/frontend/components/VideoPlayer.tsx)

Add a **"Generate Video"** button to the empty state so the user can trigger it manually:

- The component already shows a placeholder when `videoData` is null and `loading` is false
- We add an `onGenerateVideo` prop callback and a button that calls it
- The button only appears when no video has been generated yet

---

### New Flow After Change

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Gemini API

    User->>Frontend: Upload PDF
    Frontend->>Backend: POST /upload
    Backend->>Gemini API: 🔥 AI Call #1: Summary only
    Backend-->>Frontend: Returns summary + non-AI studyData
    Note over Frontend: Video panel shows "Generate Video" button
    Note over Frontend: No more AI calls until user asks

    User->>Frontend: Clicks "Generate Video"
    Frontend->>Backend: POST /generate-video
    Backend->>Gemini API: 🔥 AI Call #2: Video script
    
    User->>Frontend: Clicks "Generate Quiz"
    Frontend->>Backend: POST /generate-quiz
    Backend->>Gemini API: 🔥 AI Call #3: Quiz
```

**Net effect:** Only 1 API call on upload (summary). Everything else fires only when the user explicitly requests it, spreading the load over time.

## No Backend Changes Needed

The backend endpoints (`/generate-quiz`, `/generate-flashcards`, `/generate-video`, `/chat`) are already separate and only fire when called. No backend modifications required.

## Verification Plan

### Manual Verification
1. Start all 4 services (backend, asset service, video engine, frontend)
2. Open `http://localhost:3000` in the browser
3. Upload a PDF and verify:
   - ✅ Summary is generated (1 AI call)
   - ✅ Video panel shows a "Generate Video" button instead of auto-loading
   - ✅ No video generation starts automatically
4. Click "Generate Video" button and verify video pipeline starts
5. Switch to Quiz tab, click "Generate Quiz", verify it generates on-demand
6. Switch to Flashcards tab, click "Generate Flashcards", verify it generates on-demand
7. Confirm that the API quota pressure is significantly reduced
