# Generative UI Demo

> Ask in plain English, and an AI **builds a live, interactive interface for you**, streaming it into the page as it's written.

Generative UI Demo is a chat app where Claude doesn't just answer in text. When you ask for something visual, such as a calculator, a chart, a dashboard, a flowchart or a timer, the model composes a real HTML/SVG widget and you watch it render **token by token** in a side panel. The widgets work: buttons, sliders and inputs function, and they can send data back to the AI for follow-up answers.

**🌐 Live demo: [generative-ui-demo-pi.vercel.app](https://generative-ui-demo-pi.vercel.app)**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/KiranChandY/Generative-UI-demo)

<a href="https://generative-ui-demo-pi.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/family-gift-budget-light.webp">
    <img alt="Generative UI: Claude builds a working family gift budget tool from the prompt “build a budget tool, for gifts for family”" src="docs/screenshots/family-gift-budget-dark.webp">
  </picture>
</a>

---

## 📸 Showcase

The screenshot above shows one prompt, *“build a budget tool, for gifts for family”*, which became a working **family gift budget** tool. It includes an editable total budget, live budget, spent and remaining cards, a progress bar that turns red when you overspend, and a form to add people and gifts. Nothing was pre-built: Claude wrote the whole interface and it streamed into the preview as it was generated.

The app ships with a **dark theme by default** and a **light theme**, and widgets switch along with it:

| Dark (default) | Light |
|---|---|
| ![Family gift budget in the dark theme](docs/screenshots/family-gift-budget-dark.webp) | ![Family gift budget in the light theme](docs/screenshots/family-gift-budget-light.webp) |

More prompts to try: a compound interest calculator, a sales chart, an HTTP request flowchart, a metrics dashboard or a pomodoro timer.

## ✨ Features

- **Live streaming preview.** The widget appears and grows in real time while the model is still writing it.
- **Tool use as the rendering primitive.** The model calls a `show_widget` tool instead of dumping raw HTML into chat, so prose and UI stream in separate channels.
- **Mid-stream JSON parsing.** Tool arguments are parsed while still incomplete, so the HTML can be rendered before the JSON closes.
- **Flicker-free updates.** [morphdom](https://github.com/patrick-steele-idem/morphdom) diffs the DOM on each update instead of replacing it.
- **Safe script execution.** `<script>` tags run once the widget is complete.
- **Automatic theming.** Widgets only use shared CSS variables, so they always match the app's design system.
- **On-demand design guidelines.** A `load_guidelines` tool pulls in chart, diagram, mockup or interactive rules only when needed, which keeps prompts small.
- **Two-way bridge.** Widgets call `window.sendToAgent(data)` to send user interactions back into the conversation.

## 🎨 Design

The interface follows a Vercel-style design system built on the [Geist](https://vercel.com/geist) look:

- **Dark theme by default, plus a light theme.** Toggle it from the header; your choice is remembered.
- **Geist and Geist Mono** type with a fixed type scale, a 2 to 96px spacing scale and Tailwind radius steps.
- **Phosphor icons**, flat surfaces, hairline borders and a single easing curve for all motion. Motion is reduced when the OS asks for it.
- **Widgets theme themselves.** Generated widgets only use shared CSS variables (`--color-*`), so they switch with the app. Canvas charts are recolored in place.
- **Preview / Code tabs.** Watch the HTML stream in, then copy it, open it in a new tab or view it full screen.
- **Responsive.** On phones, the chat and the preview become two tabs.

## 🧭 Design decisions

**Widgets go through a tool call, not into the chat.** If the model writes HTML straight into its reply, prose and markup get tangled and the chat fills with code. A dedicated `show_widget` tool gives the UI its own channel, so the conversation stays readable and the preview panel has a clean source.

**Render while the model is still writing.** Waiting for a finished widget means staring at a spinner for several seconds. Parsing the tool's JSON while it's still incomplete lets the interface build itself in front of you. That wait becomes the most engaging part of the experience instead of the worst.

**Diff, don't replace.** Re-rendering the whole widget on every token would make it flash. Morphing the DOM with morphdom keeps focus, scroll position and half-typed inputs stable while the widget grows.

**One token contract for humans and the model.** Generated widgets may only use the app's `--color-*` variables. That single rule is why every widget matches the theme, switches between dark and light, and never ships a random hex value. The same tokens are exported as W3C design tokens in [`design-tokens/`](design-tokens), so the design file and the code share one source of truth.

**Load design rules only when needed.** Putting every chart, diagram and mockup rule in the system prompt makes each request slower and more expensive. A `load_guidelines` tool lets the model pull in just the module it needs.

**Default to the cheapest capable model.** The demo is public and runs on my API key, so it defaults to Claude Haiku. `MODEL` switches it for anyone running their own copy.

## 🧱 Tech Stack

| Layer    | Tech |
|----------|------|
| Backend  | Python, FastAPI, Uvicorn, Server-Sent Events (SSE) |
| AI       | Anthropic Claude API (streaming + tool use) |
| Frontend | Vanilla HTML/CSS/JS, morphdom, marked + DOMPurify, Geist, Phosphor Icons |

## 📁 Project Structure

```
Generative-UI-demo/
├── server.py              # FastAPI app: /chat SSE endpoint, tool loop, partial-JSON parser
├── tools.py               # Tool schemas: load_guidelines, show_widget
├── system.py              # System prompt with the widget rules and CSS variable contract
├── guidelines/            # Design-system modules loaded on demand
│   ├── core.md
│   ├── chart.md
│   ├── diagram.md
│   ├── interactive.md
│   └── mockup.md
├── public/                # Frontend, served from Vercel's CDN
│   ├── index.html         # Chat UI, live preview, design tokens, dark/light themes
│   ├── 404.html
│   ├── favicon.svg
│   └── og.svg             # Social sharing image
├── docs/
│   ├── GENERATIVE_UI_EXPLAINED.md   # Deep-dive on how everything works
│   └── screenshots/                 # README showcase images
├── design-tokens/         # The design system as W3C tokens (import into Penpot)
├── requirements.txt
├── .env.example           # Template for your API key
└── .devcontainer/         # One-click GitHub Codespaces setup
```

---

## 🚀 Getting Started

You need an **Anthropic API key**, which you can create at [console.anthropic.com](https://console.anthropic.com/). The app makes live calls to Claude, so it can't run without one.

### Option 0: Just try it

Open the hosted version at **https://generative-ui-demo-pi.vercel.app**. Nothing to install.

### Option 1: Live preview in your browser (no install)

1. Click the **Open in GitHub Codespaces** badge above, or go to **Code → Codespaces → Create codespace on main** on GitHub.
2. When asked, paste your `ANTHROPIC_API_KEY`. If you're not asked, add it under GitHub **Settings → Codespaces → Secrets**, or run `cp .env.example .env` in the codespace and edit the file.
3. Dependencies install automatically. In the codespace terminal, run:
   ```bash
   python server.py
   ```
4. A **preview tab opens automatically** on port `8000`. If it doesn't, open the **Ports** tab and click the 🌐 globe icon next to port 8000.

### Option 2: Run locally

**Prerequisites:** Python 3.10+ and Git.

```bash
git clone https://github.com/KiranChandY/Generative-UI-demo.git
```

```bash
cd Generative-UI-demo
```

Create a virtual environment (recommended):

```bash
python -m venv .venv
```

```bash
source .venv/bin/activate
```

On Windows, run `.venv\Scripts\activate` instead.

```bash
pip install -r requirements.txt
```

Add your API key:

```bash
cp .env.example .env
```

Then open `.env` and set `ANTHROPIC_API_KEY=...`.

Start the server:

```bash
python server.py
```

You can also start it with `uvicorn server:app --reload`.

Then open **[http://localhost:8000](http://localhost:8000)** in your browser. That's the live preview.

### ⚙️ Configuration

| Variable            | Required | Default           | Description |
|---------------------|----------|-------------------|-------------|
| `ANTHROPIC_API_KEY` | ✅       | –                 | Your Anthropic API key |
| `MODEL`             | ❌       | `claude-haiku-5-5` | Claude model used for generation |
| `PORT`              | ❌       | `8000`            | Port used by `python server.py` |

---

## 💡 Try It Out

Type any of these into the chat:

- `Give me a compound interest calculator`
- `Show me a bar chart of monthly sales`
- `Create a countdown timer`
- `Draw a flowchart of the HTTP request lifecycle`
- `Build a dashboard with key metrics`

The widget streams into the right-hand panel as it's generated. Interact with it, and the results go back to the AI for a follow-up.

## 🔍 How It Works

```
Browser ──POST /chat──▶ FastAPI ──stream──▶ Claude API
   ▲                       │
   │   SSE events:         │  • text deltas → chat bubble
   └── text / widget_delta │  • show_widget JSON deltas → partial parse → live HTML
       widget_final / done │  • load_guidelines → inject design rules, loop again
```

1. The browser sends the chat history to `POST /chat`.
2. The server streams Claude's response. Text goes straight to the chat, while `show_widget` arguments are parsed **while still incomplete** and sent out as `widget_delta` events.
3. The frontend morphs each partial HTML snapshot into the widget panel, then runs scripts on `widget_final`.
4. If Claude calls a tool, the server runs it, adds the result to the conversation, and loops until Claude is done.

For the full walkthrough, see **[docs/GENERATIVE_UI_EXPLAINED.md](docs/GENERATIVE_UI_EXPLAINED.md)**. It covers mid-stream JSON parsing, DOM diffing, script execution, CSS-variable theming, lazy guideline injection and the multi-turn tool loop.

## ☁️ Deployment

The live demo runs on [Vercel](https://vercel.com). Vercel detects the FastAPI app in `server.py` and serves `public/` from its CDN. Every push to `main` redeploys automatically. To deploy your own copy:

1. Import the repo at [vercel.com/new](https://vercel.com/new). No build settings are needed.
2. Under **Settings → Environment Variables**, add `ANTHROPIC_API_KEY`.
3. Redeploy.

## 🛠️ Troubleshooting

- **`AuthenticationError` / no response:** check that `ANTHROPIC_API_KEY` is set in `.env` or in your Codespaces secrets.
- **Model not found:** set `MODEL` in `.env` to a Claude model your account can use.
- **Port already in use:** run `PORT=8080 python server.py` and open `http://localhost:8080`.

## 🙋 My role

This project starts from the open-source [generative-ui-demo](https://github.com/sausi-7/generative-ui-demo) by sausi-7, which provided the core streaming idea. On top of it, I:

- **Redesigned the whole interface** around a Vercel-style design system: Geist type, a fixed type and spacing scale, Phosphor icons, one motion curve, reduced-motion support, and dark and light themes that the generated widgets follow too.
- **Built the design system as W3C design tokens** ([`design-tokens/`](design-tokens)) so it can be imported into a design tool and kept in sync with the code.
- **Made it responsive**, with chat and preview as two tabs on phones, and added Preview / Code tabs with copy, open-in-new-tab and full-screen.
- **Shipped it**: restructured the project, set up one-click GitHub Codespaces, deployed to Vercel and tuned the default model for cost.
- **Documented it** with this README, a [deep-dive explainer](docs/GENERATIVE_UI_EXPLAINED.md) and a case study ([`docs/case-study-source/`](docs/case-study-source)).

I used Claude Code as a pair programmer for parts of the implementation.

---

Designed and built by **[Kiran Chand Yellamelli](https://github.com/KiranChandY)**, design engineer · [Portfolio](https://kiranchandy.framer.website) · [LinkedIn](https://www.linkedin.com/in/kiran-chandy/)
