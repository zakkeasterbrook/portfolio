# Spotboom

**Status: Deployed** · Live: [spotboom.io](https://spotboom.io) · Source private · Role: founder, product architect, AI-assisted full-stack builder

## Objective
A commercial AI video platform that lets small businesses produce professional advertisements without video-production skills, editing software or prompt engineering. Designed for simplicity, mobile use, automated generation and credit-based pricing.

## Stack
Next.js, TypeScript, React, Tailwind CSS, Vercel, a libSQL database, a hosted authentication provider, hosted payment checkout, and third-party image, video and speech generation APIs.

## Capabilities
Account sign-in, user dashboard, credit-based billing and promotional credits, AI avatar and business-logo upload, automated prompt construction, selectable video duration, synthetic voice, generation history, a public video feed, reusable templates, and "Respot": recreating an existing video with your own business identity without rebuilding the prompt.

## Architecture (simplified)
```mermaid
flowchart LR
  U[Business owner on mobile] --> W[Next.js web app]
  W --> A[Authentication]
  W --> C[Credit ledger]
  W --> J[Generation job service]
  J --> G[Image, video and voice generation APIs]
  G --> S[Media storage]
  J -- status polling --> W
  S --> W
  C --- J
```

## Generation lifecycle
```mermaid
sequenceDiagram
  participant User
  participant App
  participant Credits
  participant Provider
  User->>App: Describe business, choose duration
  App->>Credits: Reserve credits
  App->>Provider: Submit generation job
  loop until complete
    App->>Provider: Poll status
  end
  alt success
    Provider-->>App: Media
    App-->>User: Preview and history
  else failure
    App->>Credits: Refund reserved credits
    App-->>User: Retry option
  end
```

## Challenges addressed
Long-running generation requests and duplicate polling; recovering credits after failed jobs; large image uploads and resizing; thumbnail generation; mobile playback performance; voice quality and pronunciation accuracy; keeping reference images consistent; simplifying the user experience; social sharing metadata and SEO.

## Outcome
A live product with the full generate, pay, preview flow. Implemented features are those listed above. Enterprise and custom-service offerings are concepts, not shipped features.

Not published: source code, configuration, customer data, pricing internals and audit scores.
