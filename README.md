# H-Trainer product demo

Private project owned by the Jelvix GitHub account roshanjhajelvix.

## Run

Serve this directory with Python 3:

    python3 -m http.server 8765

Open http://localhost:8765. No build or package installation is required. Deploy this directory to any static HTTPS host.

## Test

    node --test api-client.test.mjs

## API key

Visitors enter their own OpenAI API key in AI Coach. It stays in tab memory and requests go directly to api.openai.com. It is not stored in this repository or browser storage. API usage is billed to the visitor's project.

## Demo boundaries

Six illustrative kits. Payments, contributor earnings, payouts, messaging and video production are simulations. The personalized text sample illustrates a download flow and does not implement Office/PDF watermarking.

## Files

- index.html — interface and demo interactions
- coach-api-v1.js — sample library, retrieval, key controls and chat
- api-client-v1.mjs — OpenAI request and error handling
- api-client.test.mjs — six automated request/error tests
