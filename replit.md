# Api Dzeck Ai - REST API Gateway

## Overview
Api Dzeck Ai is a REST API gateway for accessing multiple AI/LLM providers (GPT-4, Claude, Gemini, etc.) via the g4f library without requiring provider API keys. The project serves as a pure REST API with Swagger UI documentation - no chat interface.

## User Preferences
- Language: Bahasa Indonesia
- Design: Dark theme (#1a1a2e bg, #00a896 teal accent)
- Pure REST API - no chat UI

## Recent Changes (2026-02-22)
- **Transformed to pure REST API**: Removed all chat UI (index.html, models.html, settings.html, login.html, test_api.html). Only swagger.html remains as the main page.
- **Swagger UI documentation**: Interactive API documentation at `/` with login, endpoint docs, API key management, model testing.
- **Removed endpoints**: /stream, /api/chat-history, /api/conversations, /settings, /login (form-based), /logout (form-based)
- **Kept endpoints**: /api/auth/*, /api/apikeys/*, /api/chat, /v1/chat/completions, /api/test, /api/test/all, /api/models, /api/providers, /api/model-info, /api/models/catalog, /health, /ping

## Previous Changes (2026-02-21)
- **Migrated to new Replit project (api-gateway)**: All URLs updated to `https://api-gateway--ngatwhb.replit.app`.
- **Token persistence**: Auto-backup/restore system via `src/data/db_backup.json`.
- **Virtual user**: dzeckyete / dzeckaiv1 (auto-created on startup)

## System Architecture

### Technical Stack
- **Backend**: Python Flask (REST API)
- **Frontend**: Single Swagger UI page (swagger.html)
- **Database**: Replit PostgreSQL (Neon-backed) via psycopg2
- **AI Integration**: g4f library for multiple LLM providers
- **Auth**: Session-based for Swagger UI, Bearer token for API endpoints

### API Endpoints
- `GET /` - Swagger UI documentation
- `POST /api/auth/login` - Login (returns session)
- `GET /api/auth/check` - Check session status
- `POST /api/auth/logout` - Logout
- `GET /api/apikeys` - List API keys
- `POST /api/apikeys/generate` - Generate new API key
- `DELETE /api/apikeys/<id>` - Delete API key
- `POST /api/apikeys/<id>/toggle` - Enable/disable API key
- `POST /api/chat` - Simple chat (Bearer API key auth)
- `POST /v1/chat/completions` - OpenAI-compatible endpoint (Bearer API key auth)
- `POST /api/test` - Test single provider/model
- `POST /api/test/all` - Test all providers
- `GET /api/models` - List models by provider
- `GET /api/providers` - List providers
- `GET /api/model-info` - Get model info
- `GET /api/models/catalog` - Full model catalog
- `GET /health` - Health check
- `GET /ping` - Ping/pong

## Important Files
- `src/FreeGPT4_Server.py` - Main Flask REST API server
- `src/templates/swagger.html` - Swagger UI documentation page
- `src/ai_service.py` - AI service layer (g4f integration)
- `src/database.py` - PostgreSQL database manager
- `src/config.py` - Provider/model configuration
- `src/auth.py` - Authentication utilities

## Key Technical Notes
- **Database**: PostgreSQL via DATABASE_URL. Tables: settings, personal, api_keys, conversations
- **API Key prefix**: `sk-dzeck-` + random hex
- **Keep-alive**: Self-ping every 4 minutes
- **Deploy target**: VM (always-on)
- **Production URL**: `https://api-gateway--ngatwhb.replit.app`
- **Token persistence**: Auto-backup to `src/data/db_backup.json`
