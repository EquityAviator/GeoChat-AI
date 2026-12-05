# GeoChat AI 🌍

**Talk about the world.** A conversational AI assistant for geography — ask about countries, cities, landmarks, regions and travel context in natural language. Built with the Google AI Studio stack and powered by the Gemini API.

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Gemini API](https://img.shields.io/badge/Google-Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Built with AI Studio](https://img.shields.io/badge/built%20with-Google%20AI%20Studio-9146FF?style=flat-square&logo=googlecloud&logoColor=white)](https://ai.studio)

---

## ✨ Features

- **Natural-language geography Q&A** — chat about any world location, from capitals and landmarks to climate and travel context
- **Chat history** — the conversation keeps context across turns
- **Streaming replies** — responses render as they are generated

## 🛠️ Tech stack

| Layer | Tech |
| --- | --- |
| Frontend | Node.js · web app generated from Google AI Studio |
| AI model | Google Gemini (`GEMINI_API_KEY`) |

## 🚀 Getting started (under 2 minutes)

**Prerequisites:** Node.js and a Gemini API key ([get one free here](https://ai.google.dev/gemini-api/docs/api-key)).

```bash
git clone https://github.com/EquityAviator/GeoChat-AI.git
cd GeoChat-AI
npm install
echo "GEMINI_API_KEY=your_key_here" > .env.local
npm run dev
```

Open the local URL printed in the terminal and start asking about the world.

*You can also open the app directly in [AI Studio](https://ai.studio/apps/drive/1de0Lo_Vykqyh82-GQzYQzEf2fle44Bne).*

## 🗺️ Roadmap

- [ ] Persist chat history between sessions
- [ ] Show a map alongside the answer
- [ ] Multi-language input (EN / اردو)

## 🤝 Contributing

Issues and PRs welcome — open an issue first to discuss what you'd like to change.

## License

All code is provided as-is for learning and portfolio purposes; Gemini API usage is subject to Google's terms.
