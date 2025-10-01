# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev presentation project. Slidev is a slides maker and presenter designed for developers, allowing you to create presentations using Markdown with Vue components.

## Commands

**Development:**
- `pnpm install` - Install dependencies
- `pnpm dev` - Start development server (opens at http://localhost:3030)

**Build & Export:**
- `pnpm build` - Build production-ready SPA
- `pnpm export` - Export slides to PDF/PPTX/PNG

## Project Structure

- `slides.md` - Main presentation file containing all slides in Markdown format with frontmatter configuration
- `components/` - Custom Vue components (e.g., Counter.vue) that can be used within slides
- `pages/` - Additional slide pages that can be imported into main slides using `src:` directive
- `snippets/` - Code snippets (e.g., external.ts) that can be embedded in slides using `<<< @/snippets/file.ts#region`

## Architecture

**Slide Organization:**
- Slides are written in Markdown with YAML frontmatter for configuration
- Use `---` to separate individual slides
- Slides can be split across multiple files using `src: ./pages/filename.md` directive
- Theme is configured in frontmatter (currently using 'seriph')

**Code Integration:**
- External code snippets can be referenced with region markers: `#region snippet` and `#endregion snippet`
- Monaco editor support available with `{monaco}` or `{monaco-run}` in code blocks
- TypeScript code blocks support TwoSlash for type hover information

**Vue Components:**
- Custom components in `components/` are auto-imported and available in slides
- Components can accept props and use Vue 3 Composition API with `<script setup>`
- Slidev provides built-in components like `<Tweet/>`, `<Youtube/>`, `<Toc/>`

**Styling:**
- UnoCSS for utility-first styling (can use classes like `text-center`, `mt-12`, etc.)
- Scoped styles can be added within `<style>` tags in slides.md
- Theme provides default layouts: `default`, `center`, `two-cols`, `image-right`, etc.

## Development Notes

- Uses pnpm with shamefully-hoist and auto-install-peers enabled
- Built with Vue 3 and Slidev CLI
- Deployment configured for Netlify (builds to `dist/` directory) and Vercel
