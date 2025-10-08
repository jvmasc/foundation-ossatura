# Foundation Ossatura — Monorepo

Atlas das 33 Circunstâncias Tensegrais™ + Foundation OS (código) + Governança e Rituais.
Este repositório reúne **arquitetura**, **rituais**, **modelos mentais** e **implementação**.

## Camadas
- `docs/` — Atlas, Plano Mestre, Constituições e Guias
- `src/foundation_os/` — pacote Python do sistema operacional pessoal
- `scripts/` — CLIs utilitários
- `config/` — YAMLs e presets
- `.github/` — governança via GitHub (workflows, templates, CODEOWNERS)

## Como começar
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest -q
python scripts/run_daily.py --config config/example_config.yaml --state state.json
```

## Visão
- **Fractal**: indivíduo ↔ fundação ↔ cidade-escola
- **Tensegral**: tensão contínua + compressão seletiva = estabilidade dinâmica
- **Governança no código**: PRs, revisões, versionamento, auditoria e rituais automatizados
