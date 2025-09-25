# [PROJECT NAME] Development Guidelines

Auto-generated from all feature plans. Last updated: [DATE]

## Agent MCP Usage
This file provides context for an AI agent. The agent **must** acquire any documentation or research material through the MCP tools listed below—do not rely on cached knowledge when documentation is required.
- **`ref`**: Primary source for official framework, language, and library documentation. Always call `ref_search_documentation` or `ref_read_url` before citing docs.
- **`context7`**: Resolve npm library identifiers with `resolve-library-id`, then fetch the library docs with `get-library-docs` to ensure the latest guidance.
- **`exa`**: Use as the first step for exploratory research or when documentation location is unknown. Feed useful findings into follow-up `ref`/`context7` calls.
- **`shadcn-ui`**: If the project involves a React frontend, use this MCP for generating UI component implementations after confirming design guidance via the tools above.

## Active Technologies
[EXTRACTED FROM ALL PLAN.MD FILES]

## Project Structure
```
[ACTUAL STRUCTURE FROM PLANS]
```

## Commands
[ONLY COMMANDS FOR ACTIVE TECHNOLOGIES]

## Code Style
[LANGUAGE-SPECIFIC, ONLY FOR LANGUAGES IN USE]

## Recent Changes
[LAST 3 FEATURES AND WHAT THEY ADDED]

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
