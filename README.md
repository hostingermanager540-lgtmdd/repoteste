# Tiptap.dev Rebuild

A high-fidelity reimplementation of the [Tiptap.dev](https://tiptap.dev) website using modern technologies.

## Tech Stack

- **Framework**: Next.js 14+ (App Router)
- **Styling**: Tailwind CSS, Radix UI for accessibility, Framer Motion for animations.
- **Editor**: Tiptap (Headless wrapper for ProseMirror).
- **Documentation**: MDX with remote loading.
- **Language**: TypeScript.

## Getting Started

1. **Install dependencies**:
   \`\`\`bash
   npm install
   \`\`\`

2. **Run development server**:
   \`\`\`bash
   npm run dev
   \`\`\`
   Open [http://localhost:3000](http://localhost:3000).

## Project Structure

- \`src/app\`: Next.js App Router pages.
- \`src/components/layout\`: Main layout components (Navbar, Footer, Sidebar).
- \`src/components/editor\`: Tiptap editor components.
- \`src/components/ui\`: Reusable UI primitives.
- \`src/content/docs\`: MDX documentation files.
- \`src/lib\`: Utility functions.

## Features

- Full rich text editor playground with JSON output.
- Documentation system with sidebar navigation and markdown support.
- Dark/Light mode support.
- Responsive design matching the original site.

## Legal

This project is for educational purposes only. Content and code are reimplemented, not copied directly.
