# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a configuration repository for the OpenCode AI assistant tool. It contains configuration files that define tool permissions, AI provider settings, and model configurations.

## Key Files

- `opencode.json` - Main configuration file that defines:
  - Theme and auto-update settings
  - Tool permissions (write, bash, read, edit, glob, grep)
  - Permission levels for different operations (webfetch: allow, bash: ask, edit: ask, skill: allow)
  - AI provider configurations for OpenAI-compatible, Anthropic, and Google Gemini models
  - Custom provider endpoints using environment variable `CODE_API_KEY` for authentication

## Configuration Structure

The `opencode.json` follows the OpenCode schema and includes three custom providers:
- **hajimi-openai**: OpenAI-compatible provider with GPT-5 and GPT-5.1 models
- **hajimi-anthropic**: Anthropic provider with Claude Sonnet 4 model
- **hajimi-gemini**: Google provider with Gemini 2.5 Flash model

All providers use custom base URLs (http://address:port/v1) and authenticate via the `CODE_API_KEY` environment variable.
