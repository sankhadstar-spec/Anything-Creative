Anything Creative 🚀

Branded by SHANKH

Anything Creative is an all-in-one, single-file AI web application built on Google Gemini APIs. It combines a ChatGPT-style conversational experience with real-time web search grounding, studio-grade 4K image generation, real-time photo editing, multi-format document analysis, an interactive live code sandbox, and multi-speaker AI podcast generation.

✨ Key Features

💬 Universal Central Chat Window

Auto-Routing Intent Detection: Ask for general answers, 8K artwork, photo edits, or web app code in a single prompt window. No manual model switching required.

Realistic Human Tone: Pre-configured system instructions eliminate dry robotic clichés and generic filler phrases.

Full Text Selection & Copy: Dedicated one-click copy buttons on every message and code block with uninhibited native text selection.

🎨 Studio Image Generator & Photo Editor

Imagen 4 Studio: Generate hyper-realistic 4K artwork, 3D renders, and cinematic photography.

Gemini Photo Editor Pro: Upload any photo and transform it using natural language prompts (e.g., "Change background to a rainy cyberpunk night" or "Convert into a 35mm film shot").

Iterative Memory: Remembers your previously generated or uploaded photo so you can make continuous follow-up adjustments in thread.

🌐 Live Web Grounding & Link/File Reader

Live Web Search: Integrated Google Search grounding with interactive source citations.

Dynamic Time Sync: Automatic date context injection ensures accurate, up-to-date real-time answers.

Universal File Uploads: Analyze documents (.pdf, .txt, .md, .json, .csv, .doc), code files (.js, .py, .html, .css), and web URLs (http://, https://).

🛠️ In-App Live Code Preview & Interactive Sandbox

Instant Code Execution: Run HTML, CSS, JavaScript, and Tailwind CSS code blocks live within an isolated sandbox canvas.

Viewport Switcher: Preview designs across Desktop, Tablet, and Mobile device frames.

Iterative Development & Deployment: Build on generated apps step-by-step through chat and export production-ready .html files in one click.

🎙️ Multi-Speaker AI Podcast Generator

Gemini TTS Engine: Convert any topic or paste text into a two-person conversational podcast dialogue ("Alex" and "Sam") using multi-speaker voice synthesis.

⚡ Quick Start

Option 1: Run Locally

Since Anything Creative is a lightweight, single-file application, you can run it without any local build tools or dependencies:

Clone this repository:

git clone https://github.com/sankhadstar-spec/Anything-Creative.git


Open index.html in any modern web browser.

Enter your Google Gemini API Key inside the AI Memory & Tone settings modal (or set window.GEMINI_API_KEY).

Option 2: Deploy to GitHub Pages (Free Web Link)

Go to your repository on GitHub: https://github.com/sankhadstar-spec/Anything-Creative.

Click Settings > Pages (on the left menu).

Under Build and deployment > Branch, select main (or master) and / (root).

Click Save.

Your live site will be deployed at:

https://sankhadstar-spec.github.io/Anything-Creative/


🔑 Getting a Gemini API Key

Visit Google AI Studio.

Sign in with your Google Account and click Get API Key.

Copy your key and paste it into the AI Memory & Settings modal inside the app. Your key is stored securely in your browser's local storage.

🛠️ Tech Stack

Frontend: Single-file HTML5, Tailwind CSS, Font Awesome icons.

Markdown Parsing: marked.js with highlight.js syntax highlighting.

AI Engine:

gemini-2.5-flash-preview-09-2025 (Conversational LLM & Multimodal Vision)

imagen-4.0-generate-001 (Text-to-Image Generation)

gemini-2.5-flash-image-preview (Real-time Photo Editing)

gemini-2.5-flash-preview-tts (Multi-Speaker Audio Synthesis)

📄 License

Distributed under the MIT License. See LICENSE for more information.
