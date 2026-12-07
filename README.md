# Awesome Mobile Web Development [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A highly curated list of awesome tools, applications, extensions, and workflows for engineering full-stack web applications entirely on mobile devices.

Building production-ready software doesn't require a heavy desktop setup. This list focuses on high-velocity, mobile-first development environments centered around modern web stacks running directly on mobile hardware.

---

## Contents

- [Terminal & Linux Environments](#terminal--linux-environments)
- [iOS & Cross-Platform Shells](#ios--cross-platform-shells)
- [SSH & Remote Development](#ssh--remote-development)
- [Terminal Workflow](#terminal-workflow)
- [Code Editors & IDEs](#code-editors--ides)
- [Browser & Cloud IDEs](#browser--cloud-ides)
- [AI & Productivity](#ai--productivity)
- [Frontend Frameworks & Tooling](#frontend-frameworks--tooling)
- [Package Managers & Runtimes](#package-managers--runtimes)
- [Database & Backend BaaS](#database--backend-baas)
- [Testing & Debugging](#testing--debugging)
- [Deployment & Hosting](#deployment--hosting)
- [Guides & Learning](#guides--learning)
- [Communities](#communities)
- [Related Awesome Lists](#related-awesome-lists)

---

## Terminal & Linux Environments

*   [Proot-Distro](https://github.com/termux/proot-distro) - An official Termux utility to easily manage and run isolated Linux distributions (Ubuntu, Debian) inside Termux without root.
*   [Termux](https://termux.dev/) - A powerful terminal emulator and Linux environment for Android. No root required.
*   [Termux:API](https://github.com/termux/termux-api) - Expose device functionalities (like clipboard, camera, and storage) directly to the Termux command line.
*   [Zsh + Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) - Enhance your Termux shell with autocomplete, syntax highlighting, and themes to make navigating directories on a small screen incredibly efficient.

## iOS & Cross-Platform Shells

*   [a-Shell](https://github.com/holzschu/a-shell) - A fast iOS shell with Python, JavaScript, and Unix utilities compiled to WebAssembly—ideal for scripting and Shortcuts integration when a full Linux userland is not available.
*   [Blink Shell](https://blink.sh/) - A professional SSH and Mosh client for iOS with local shell support, built for developers who pair a phone with a remote Linux box.
*   [iSH](https://ish.app/) - Alpine Linux in a user-mode x86 emulator on iOS, giving iPhone users a Termux-like shell experience with emulation overhead on heavier workloads.

## SSH & Remote Development

*   [ConnectBot](https://github.com/connectbot/connectbot) - Open-source SSH client for Android—pair with `tmux` on a VPS or home server for a stable full-stack dev session that survives app switches.
*   [Mobile SSH](https://mobile-ssh.github.io/docs/port-forwarding/#common-examples) - SSH client for Android and iOS that forwards a remote development server to the phone’s loopback address for browser previews.
*   [Tailscale](https://tailscale.com/) - Zero-config mesh VPN that makes SSHing into your home server or VPS from a phone painless without exposing ports publicly.
*   [Termius](https://termius.com/) - Polished cross-platform SSH client with SFTP, snippet sync, and team vaults—popular for mobile-to-server workflows.

## Terminal Workflow

*   [lazygit](https://github.com/jesseduffield/lazygit) - Terminal UI for Git that makes staging, committing, and reviewing diffs far faster than raw `git` commands on a small keyboard.
*   [tmux](https://github.com/tmux/tmux) - Terminal multiplexer essential for keeping dev servers, SSH sessions, and long builds alive when you switch apps or lose connectivity.

## Code Editors & IDEs

*   [Acode](https://acode.foxdebug.com/) - A powerful, lightweight text editor and IDE for Android with a fast, built-in HTML/server preview feature.
*   [Acode Git Extension](https://github.com/Acode-Foundation/acode-plugin-git) - Native Git integration for Acode via the Executor API—stage, commit, branch, and push without leaving the editor.
*   [Acode Prettier Extension](https://github.com/Acode-Foundation/acode-plugin-prettier) - Keeps your code automatically formatted on save inside Acode, matching the standard formatting of desktop environments.
*   [code-server](https://github.com/coder/code-server) - Run VS Code locally inside Termux or on a remote server and access the full IDE UI via any mobile browser.
*   [Neovim](https://neovim.io/) - Vim-fork focused on extensibility and usability, highly optimized for blazing-fast terminal editing on phones.
*   [TrebEdit](https://trebedit.com/) - Android web-focused editor with a built-in device preview and JavaScript console—great for quick HTML/CSS/JS iteration without a laptop.

## Browser & Cloud IDEs

*   [GitHub Codespaces](https://github.com/features/codespaces) - Full VS Code dev environments in the browser—open a repo on your phone and code with cloud compute when on-device ARM limits bite.
*   [StackBlitz](https://stackblitz.com/) - Instant browser-based Node.js and frontend sandboxes with no local install, useful for prototyping React and Vite apps from any mobile browser.
*   [vscode.dev](https://vscode.dev/) - Lightweight VS Code in the browser for quick edits, PR reviews, and extension-powered workflows without spinning up a full Codespace.

## AI & Productivity

*   [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) - An agentic CLI tool by Anthropic for terminal-based coding, refactoring, and seamless git operations.
*   [Cursor](https://cursor.com/) - AI-native editor (desktop and cloud agents) for agentic coding workflows—pair with SSH or Codespaces when you want IDE-grade assistance beyond the terminal.
*   [GitHub CLI (gh)](https://cli.github.com/) - Bring GitHub pull requests, issues, and repository management straight to your Termux terminal.
*   [OpenRouter](https://openrouter.ai/) - A unified API to access a massive selection of LLMs, perfect for powering lightweight mobile terminal clients.

## Frontend Frameworks & Tooling

*   [React](https://react.dev/) - The dominant UI library for modern full-stack web apps; runs smoothly in Termux for Next.js and Vite projects on Android.
*   [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS that keeps stylesheet edits short and fast to type on a phone—pairs well with component libraries like shadcn/ui.
*   [Vite](https://vite.dev/) - Fast dev server and bundler with lower cold-start overhead than webpack-heavy stacks—ideal for mobile-local frontend development.

## Package Managers & Runtimes

*   [Bun](https://bun.sh/) - A fast all-in-one JavaScript runtime, bundler, test runner, and package manager designed for speed.
*   [FnM (Fast Node Manager)](https://github.com/Schniz/fnm) - A blazing fast Node.js version manager built in Rust, perfect for quickly switching Node versions in a tight mobile terminal environment.
*   [Node.js](https://nodejs.org/) - Run server-side JavaScript, use npm/npx, and spin up local development servers directly on-device.
*   [pnpm](https://pnpm.io/) - Fast, disk space efficient package manager—crucial for managing limited storage space on mobile devices.

## Database & Backend BaaS

*   [Drizzle ORM](https://orm.drizzle.team/) - Lightweight TypeScript ORM with minimal overhead—popular in mobile Termux Next.js stacks alongside Neon or local Postgres.
*   [Neon](https://neon.tech/) - Serverless Postgres with a generous free tier; connect from Termux without running a database locally on limited phone storage.
*   [Prisma](https://www.prisma.io/) - Next-generation Node.js and TypeScript ORM. Works perfectly with Supabase and makes writing type-safe database queries seamless even when typing on a virtual keyboard.
*   [Supabase](https://supabase.com/) - An open-source Firebase alternative providing a full Postgres database, authentication, and instant API pipelines.
*   [Turso](https://turso.tech/) - An edge-hosted database based on libSQL/SQLite that is incredibly lightweight and perfect for mobile-first testing and prototyping.

## Testing & Debugging

*   [Eruda](https://github.com/liriliri/eruda) - Mobile console for inspecting DOM, network, and logs in the browser—essential when desktop DevTools are not an option.
*   [Playwright](https://playwright.dev/) - End-to-end testing framework that can run headless in Termux or remotely via CI for validating full-stack flows built on mobile.
*   [Vitest](https://vitest.dev/) - Fast unit test runner that pairs with Vite—runs comfortably in Termux for quick feedback loops without a desktop.

## Deployment & Hosting

*   [Fly.io CLI](https://fly.io/docs/flyctl/) - Deploy containers and full-stack apps from Termux with `flyctl`—no desktop required for shipping to production.
*   [Railway CLI](https://docs.railway.com/guides/cli) - Manage Railway projects, environments, and deploys from the terminal on your phone.
*   [Vercel CLI](https://vercel.com/docs/cli) - Deploy Next.js and frontend projects straight from Termux after a `git push` or local build.

## Guides & Learning

*   [Coding on Android (Cosyra)](https://cosyra.com/guides/coding-on-android.html) - Comprehensive 2026 guide comparing Termux, SSH, browser IDEs, and cloud terminals for Android development.
*   [Mobile Coding Terminal Guide (Cosyra)](https://cosyra.com/guides/mobile-coding-terminal.html) - Deep dive on local shells (Termux, iSH, a-Shell) vs SSH and cloud options for phone-based coding.
*   [Running Full-Stack Next.js on Android (DEV.to)](https://dev.to/codevix25/running-full-stack-nextjs-development-on-android-using-termux-acode-editor-252m) - Step-by-step Termux + Acode setup for Next.js, Drizzle, and Neon on a phone.

## Communities

*   [Acode Discord/Telegram](https://acode.foxdebug.com/) - Active chat communities of mobile developers optimizing their Acode workflows.
*   [r/termux](https://www.reddit.com/r/termux/) - The official Subreddit for Termux tips, scripting guides, and environment troubleshooting.

## Related Awesome Lists

*   [awesome-local-ai-android](https://github.com/aeewws/awesome-local-ai-android) - Curated Android-first local AI apps, Termux tools, and mobile coding workflows—complements this list's web stack focus.
*   [awesome-mobile-development](https://github.com/brandonhimpfen/awesome-mobile-development) - Broader mobile development tools covering native iOS, Android, and cross-platform frameworks.

---

## Contributing

Contributions are welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
