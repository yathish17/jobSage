# jobSage

# JobSage (a.k.a PluggedIn)
> AI-powered job outreach automation 🚀

## 🔹 What it Does
- Scrapes recruiters and HR leads from LinkedIn & websites
- Enriches missing emails using free APIs
- Stores everything in a master Excel/CSV
- Auto-sends personalized emails with resume + cover letter
- Integrates with Claude via MCP for natural language control

## 🔹 Tech Stack
- [Browser Use](https://github.com/browser-use/web-ui) for web automation
- Python (Pandas, Playwright, smtplib)
- Free APIs (Clearbit, Hunter.io free tier)
- MCP (Model Context Protocol) server for AI integration
- Claude / ChatGPT as AI orchestration layer

## 🔹 Repo Structure
- `scripts/` → core Python scripts
- `mcp_server/` → MCP integration layer
- `data/` → input & output files
- `ui/` → optional Web UI
