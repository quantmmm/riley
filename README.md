# Riley

Blueprint-driven development with memory, intelligence, and self-healing.

This repository contains Riley — the Monster that remembers, learns, and evolves.
See the docs and .riley/ for specs, memory, and configuration.

Quick start:
1. Install dependencies: `npm ci`
2. Build: `npm run build`
3. Run CLI: `node dist/cli.js --help`

More in the documentation and the project README.

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

# Node
node_modules/
dist/
.env

# Riley local state
.riley/memory/
.riley/vitals/
.riley/snapshots/

# Logs
*.log
