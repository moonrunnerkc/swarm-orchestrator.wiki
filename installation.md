# Installation

## Prerequisites

Before installing, ensure you have:

1. **Node.js 18+** — Check with `node --version`
2. **GitHub Copilot CLI** — Install via `gh extension install github/gh-copilot`
3. **Git** — Any recent version

## Clone and Build

```bash
git clone https://github.com/moonrunnerkc/copilot-swarm-orchestrator.git
cd copilot-swarm-orchestrator
npm install
npm run build
```

## Global Installation (Optional)

If you want the `swarm` command available globally:

```bash
npm link
```

After linking, you can run commands with `swarm` instead of `npm start`:

```bash
swarm demo-fast
swarm plan "build a todo app"
```

## Verify Installation

Run the test suite to confirm everything works:

```bash
npm test
```

You should see 317 passing tests.