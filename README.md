# ProductPulse 🚀

A **TAC Tactic Agentic Coding** practice project demonstrating an end‑to‑end autonomous AI development workflow powered by ADW commands.

## Overview
ProductPulse is a simple product listing application built entirely through AI‑agent commands. The project showcases workflow:

1. **Issue creation** → **ADW `/feature` / `/implement`** → **Autonomous implementation**  
2. **Automated testing** with Vitest  
3. **CI/CD** via GitHub Actions → **Vercel deployment**

All features are implemented via slash‑commands (ADW) rather than manual coding, emphasizing the use of AI‑driven development.

## Repository Structure
```
ProductPulse/
├── .claude/commands/          # ADW command scripts
│   ├── implement          # Core implementation script
│   ├── feature            # Issue creation script
│   └── test               # Test suite command
├── app/                       # Next.js app source
│   ├── layout.tsx
│   ├── page.tsx              # Product list page
│   ├── products/
│   │   └── [id]/page.tsx      # Product detail placeholder
│   └── components/
│       └── ProductCard.tsx
├── app/api/
│   └── products/
│       └── route.ts           # API route with pagination & filtering
├── __tests__/                 # Test suite
│   └── api/products.test.ts
├── vitest.config.ts           # Test runner config
├── README.md
└── vercel.json                # Vercel build config
```

## Agentic Workflow Commands
| Command | Description |
|--------|-------------|
| `/feature` | Creates a GitHub issue for a new feature (e.g., "Product List") |
| `/implement` | Executes the implementation of the selected issue using AI‑generated code |
| `/test` | Generates and runs automated tests for implemented features |
| `/deploy` | Triggers Vercel deployment (will be added later) |

These commands are stored in `/.claude/commands/` and are invoked during the CI process.

## Development Workflow
1. **Create Issue**  
   Run `/feature "Product List"` to generate a GitHub issue with acceptance criteria.
2. **Implement**  
   Run `/implement "Product List"` – the script builds the UI, API, and data handling.
3. **Test**  
   Run `/test "API Integration"` – runs Vitest suite to validate API behavior.
4. **Deploy**  
   After merges, deployment is handled automatically by Vercel CI.

## Running Locally

```bash
# 1️⃣ Install dependencies
npm install

# 2️⃣ Start dev server
npm run dev

# 3️⃣ Run tests
npm test   # or `npx vitest run`

# 4️⃣ Build for production
npm run build
```

## Live Demo
✅ *Deployed on Vercel* – URL: https://productpulse.vercel.app

## CI/CD Pipeline
- **GitHub Actions** automatically runs on push:
  - Installs dependencies
  - Runs `npm test`
  - Lints code (`next lint`, `eslint`)
  - Builds the Next.js app
- **Vercel** detects the repo and performs the final build and deployment.

## Future Improvements
- Add more feature issues (routing, API enhancement, etc.)
- Expand test coverage
- Implement additional ADW commands (`/deploy`, `/review`)

---

**License:** MIT  
**Built with** ❤️ using Next.js, React, and AI‑driven agentic workflow tools.