<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
    <img src="docs/assets/mark-light.svg" alt="" width="74" height="72" align="absmiddle">
  </picture>
  &nbsp;readapt
</h1>

<p align="center"><strong>Visual Impairment Prediction and Content Adaptation System</strong></p>

<p align="center">
  <a href="https://readapt.theodoro.dev/"><img src="https://img.shields.io/website?url=https%3A%2F%2Freadapt.theodoro.dev&amp;label=demo&amp;style=flat-square&amp;labelColor=111111" alt="Live demo status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-666660?style=flat-square&amp;labelColor=111111" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/next.js-15-666660?style=flat-square&amp;labelColor=111111" alt="Next.js 15">
</p>

<p align="center"><a href="https://readapt.theodoro.dev/"><strong>Live demo</strong></a> · <a href="#how-the-page-adapts">How the page adapts</a> · <a href="#overall-system-flow">System flow</a> · <a href="#run-it-locally">Run it locally</a> · <a href="#limits">Limits</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <img src="docs/assets/hero-light.svg" alt="One page drawn four times, as the four leaves of a folded sheet. From left to right the lines of text get thicker and fewer: twelve thin lines, then eight, then six, then four thick ones. The last leaf is purple." width="880">
  </picture>
</p>

<p align="center"><sub>The same page at the reader's four type sizes, <code>normal</code> to <code>extra-large</code>. The drawing shows the direction, not the scale. The real steps are in <a href="#how-the-page-adapts">the table below</a>.</sub></p>

## Overview

Readapt is an eBook reader that adapts to the person reading. It takes one photo of the reader, gets back a visual impairment score, and sets the book list and the book itself in one of four type sizes. The reader can overrule the pick.

This system combines computer vision techniques for face analysis with machine learning to predict visual impairment levels and provide content adaptation recommendations. The model is trained on the CelebA dataset, using relevant facial features to estimate the likelihood of visual impairment. The content adaptation suggestions aim to improve accessibility for users with different levels of visual abilities.

## How the page adapts

The score picks one of four settings. The thresholds are in [`src/store/accessibilityStore.ts`](src/store/accessibilityStore.ts) and what each setting changes is in [`src/hooks/useAccessibilitySettings.ts`](src/hooks/useAccessibilitySettings.ts).

| Score | Level | Type size | Book font | List columns |
|---|---|---|---|---|
| below 4 | Low | `normal` | 100% | 4 |
| 4 to below 5.5 | Low | `large` | 115% | 3 |
| 5.5 to below 7.5 | Medium | `very-large` | 140% | 2 |
| 7.5 and above | High | `extra-large` | 160% | 2 |

Level is the predicted impairment level. Book font is the font size inside the open book. List columns is the book list on medium screens and wider.

A feedback card lets the reader switch among the four sizes and confirm one. The setting is kept in the browser's local storage.

## Overall System Flow

```mermaid
        graph TD
        accTitle: Overall system flow
        accDescr: Six boxes in one line, top to bottom. User uploads image, API processes image, extract face features, predict impairment level, generate adaptation recommendations, return results to user.
        A[User Uploads Image] --> B[API Processes Image]
        B --> C[Extract Face Features]
        C --> D[Predict Impairment Level]
        D --> E[Generate Adaptation Recommendations]
        E --> F[Return Results to User]
```

1. A user uploads an image through the API.
2. The API processes the image and extracts face features.
3. The pre-trained model predicts the visual impairment level.
4. Content adaptation recommendations are generated based on the prediction.
5. The results are returned to the user, including the predicted impairment level, recommended font size, and content density.

## Run it locally

```bash
bun install
bun run db:push
bun run dev
```

The app checks nine environment variables at start, listed in [`src/env.ts`](src/env.ts): a Postgres URL, the Cloudflare R2 account, keys, bucket and public URL, `NEXTAUTH_SECRET`, `NODE_ENV`, and `NEXT_PUBLIC_API_URL`, the address of the model service. `bun run populate-books` copies up to 1000 Project Gutenberg EPUBs into the bucket and the `books` table. `bun run test` runs the Vitest component tests.

## Limits

- The model is not in this repository. The service that scores the photo, and the training steps described below, live outside it. This app calls that service at `NEXT_PUBLIC_API_URL` and stores what comes back.
- No accuracy is reported. Nothing in this repository measures how well a face photo predicts visual impairment.
- The label the model learns is a score calculated from CelebA face attributes such as `Eyeglasses` and `Narrow_Eyes`. It is a proxy, not an eye test.
- The photo is kept. It is uploaded to the bucket, and its score and ten attribute flags are saved in Postgres.
- Feedback is saved in the `reinforcement_acessibility` table. Nothing in this repository retrains the model with it.
- No CI workflow runs the tests.

## System Components

Each step list says what its folded flowchart draws.

### 1. Data Processing and Model Training

1. The CelebA dataset is downloaded and extracted.
2. The data is processed, combining attribute annotations and partition information.
3. Relevant features for visual impairment are selected and analyzed.
4. A visual impairment score is calculated based on selected features.
5. A Random Forest Classifier is trained to predict visual impairment levels (Low, Medium, High).
6. The trained model and scaler are saved for later use.

<details>
<summary>Flowchart: data processing and model training</summary>

```mermaid
    graph TD
        accTitle: Data processing and model training
        accDescr: Seven boxes in one line, top to bottom. Download CelebA dataset, extract dataset, process data, analyze data, calculate visual impairment score, train random forest classifier, save model and scaler.
        A[Download CelebA Dataset] --> B[Extract Dataset]
        B --> C[Process Data]
        C --> D[Analyze Data]
        D --> E[Calculate Visual Impairment Score]
        E --> F[Train Random Forest Classifier]
        F --> G[Save Model and Scaler]
```

</details>

### 2. Feature Extraction

1. An input image is provided for analysis.
2. Face detection is performed using the face_recognition library.
3. If a face is detected, face encoding is extracted.
4. The face encoding is mapped to simplified features (e.g., Eyeglasses, Narrow_Eyes, etc.).
5. If no face is detected, an error is returned.

<details>
<summary>Flowchart: feature extraction</summary>

```mermaid
        graph TD
        accTitle: Feature extraction
        accDescr: Input image leads to face detection, then to a decision, face detected. Yes leads to extract face encoding, then map to simplified features. No leads to return error.
        A[Input Image] --> B[Face Detection]
        B --> C{Face Detected?}
        C -->|Yes| D[Extract Face Encoding]
        D --> E[Map to Simplified Features]
        C -->|No| F[Return Error]
```

</details>

### 3. Content Adaptation

1. Face features are extracted from the input image.
2. The features are scaled using the pre-trained scaler.
3. The Random Forest Classifier predicts the visual impairment level.
4. Based on the prediction, content adaptations are determined.
5. Recommendations for font size and content density are returned.

<details>
<summary>Flowchart: content adaptation</summary>

```mermaid
        graph TD
        accTitle: Content adaptation
        accDescr: Five boxes in one line, top to bottom. Extract face features, scale features, predict impairment level, determine content adaptations, return recommendations.
        A[Extract Face Features] --> B[Scale Features]
        B --> C[Predict Impairment Level]
        C --> D[Determine Content Adaptations]
        D --> E[Return Recommendations]
```

</details>

## Technologies Used

- Next.js
- Elysia
- FastAPI
- Google Cloud
- React
- Drizzle
- scikit-learn
- OpenCV
- Seaborn

## License

MIT. See [`LICENSE`](LICENSE).
