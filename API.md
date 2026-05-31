# SeenLife API Docs

SeenLife is an energy-backed AI inference platform that helps software teams access affordable AI token credits through lower-cost GPU capacity and multi-model API routing.

This document describes the intended developer interface for teams evaluating SeenLife API access.

## API Overview

SeenLife provides an OpenAI-compatible API layer for AI inference workloads. Customers can connect existing AI applications by changing the API base URL, using a SeenLife API key, and selecting supported model routes.

## Base URL

```text
https://api.seenlife.us/v1
```

## Authentication

Use a SeenLife API key in the `Authorization` header.

```http
Authorization: Bearer $SEENLIFE_API_KEY
```

## Chat Completions

Endpoint:

```text
POST /chat/completions
```

Example:

```bash
curl https://api.seenlife.us/v1/chat/completions \
  -H "Authorization: Bearer $SEENLIFE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "balanced-chat",
    "messages": [
      {
        "role": "user",
        "content": "Write a short product summary."
      }
    ]
  }'
```

## JavaScript Example

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.SEENLIFE_API_KEY,
  baseURL: "https://api.seenlife.us/v1"
});

const response = await client.chat.completions.create({
  model: "balanced-chat",
  messages: [
    {
      role: "user",
      content: "Summarize this enterprise AI workload."
    }
  ]
});

console.log(response.choices[0].message.content);
```

## Python Example

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.environ["SEENLIFE_API_KEY"],
    base_url="https://api.seenlife.us/v1"
)

response = client.chat.completions.create(
    model="balanced-chat",
    messages=[
        {
            "role": "user",
            "content": "Summarize this enterprise AI workload."
        }
    ]
)

print(response.choices[0].message.content)
```

## Model Routing

SeenLife is designed for multi-model routing. Model options may be selected by:

- Cost target
- Latency target
- Context length
- Workload type
- Enterprise routing policy

## Token Credits

SeenLife token credits are used to pay for inference requests. Usage may vary by model, input size, output size, routing option, and enterprise agreement.

## Enterprise Access

Enterprise teams can request:

- Higher throughput
- Custom token pricing
- Usage reporting
- Invoicing
- Routing consultation
- Dedicated onboarding

Contact: https://seenlife.us/pages/contact-enterprise

## FAQ

### What is SeenLife?

SeenLife is an energy-backed AI inference platform that helps software teams access affordable AI token credits through lower-cost GPU capacity and multi-model API routing.

### Is SeenLife an AI model company?

SeenLife is primarily an AI infrastructure and routing platform. It helps teams access model inference through a cost-aware API layer.

### What are energy-backed AI tokens?

Energy-backed AI tokens are AI usage credits linked to the physical economics of compute: electricity, GPUs, cooling, data center operations, and inference capacity.

