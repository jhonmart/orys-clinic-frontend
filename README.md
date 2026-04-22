# Nuxt Minimal Starter

### 1. **Configuração do pre-commit**

```sh
pip install pre-commit
pre-commit install
```

### Configuração para emoji no commit:

> seatonjiang.gitmoji-vscode

#### Quando não saber qual usar:

- ✨feat: A new feature.
- 🐛fix: A bug fix.
- 📝docs: Documentation-only changes.
- 💄style: Formatting or style changes that do not affect code logic.
- ♻️refactor: Code changes that neither fix a bug nor add a feature.
- ⚡️perf: Performance improvements.
- 🧪test: Adding or refactoring tests.
- 🧱 chore: Routine tasks or maintenance.
- 👷build: Changes affecting the build system or external dependencies.
- 💚ci: Changes to CI configuration files.
- ⏪revert: Reverting a previous commit.

## Testes

Executar testes unitários/integração com Vitest:

```bash
npm run test
```

#### Testes com geração de UI

```bash
npm run test --reporter=html
```

## Lint e formatação

Verificar lint:

```bash
npm run lint:check
```

Corrigir problemas e formatar:

```bash
npm run lint:fix
npm run style:check
```

## CI/CD

Gerar a release:

```bash
npm run gen:release
```

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
