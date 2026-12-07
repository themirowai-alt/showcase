# Showcase — Adrián Félix

Products I designed and built end to end. Source code is private (client / commercial work); this repo shows what they do.

---

## Pierre — multimodal AI assistant (voice + vision + agent)

My most complex project: a personal AI assistant that sees, listens and acts on the computer.

![Pierre](pierre/app.png)

- **Real-time voice** (Gemini Live) with speaker recognition: it knows who is talking and only answers when addressed.
- **Agentic system**: Hermes agent controls the browser and terminal, streamed live inside the app.
- **Computer vision**: webcam gaze detection plus hand gestures (point, stop, thumbs up/down, pinch to drag windows).
- **3D holograms controlled by hand**: solar system, Google-Earth-style globe (CesiumJS) with live flights, satellites and earthquakes, 3D lab and a mini game.
- **Long-term memory and self-learning**: a model trained on my reactions decides when it should speak; it records classes and writes notes and calendar tasks.
- **Connectors**: Google (MCP), Spotify and any MCP server.

Stack: Python, FastAPI, Gemini Live, OpenRouter, MediaPipe, Three.js, CesiumJS, MCP, Ollama (bge-m3).

---

## Mirrow — AI platform in production · [mirrowai.com](https://mirrowai.com)

![Mirrow](mirrow/landing.png)

Live community platform with AI features: 20+ serverless functions orchestrating LLM, image and video generation, AI moderation and Stripe payments.

Stack: React, TypeScript, Supabase (Edge Functions, Postgres, Auth), Stripe.

<img src="mirrow/mobile.png" width="260">

---

## Ghoosted — Instagram analytics extension (paid product)

![Ghoosted](ghoosted/landing.png)

Browser extension with a paid tier that gives advanced profile insights. Screens use demo accounts.

![Ghoosted extension](ghoosted/extension.png)

Stack: Chrome Extension (MV3), JavaScript, Stripe, landing page.

---

📫 Hire me on Upwork for AI automation, agents and integrations.
