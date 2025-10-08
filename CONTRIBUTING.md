# Contribuindo

## Fluxo
- Branches: `main` (protegida), `develop` (integração), `feat/*`, `fix/*`, `doc/*`
- Commits: **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`)
- PRs: 1 revisor mínimo + checks verdes
- Releases: automatizadas via GitHub Actions

## Padrões
- Python >= 3.10
- Lint/Format: ruff + black
- Testes: pytest (cobertura mínima 80% para módulos críticos)
- Segurança: Dependabot, CodeQL, revisão de secrets

## Ritos
- `docs/CHANGELOG.md` é gerado automaticamente
- Toda feature deve mapear pelo menos 1 KPI (K-Score, ROF, ROV ou Alea)
