powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv init
uv venv
.venv\Scripts\activate
uv add -r requirements.tx# deepagents
