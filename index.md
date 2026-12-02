---
layout: default
title: ObservaUPA
---

# ObservaUPA

Sistema de gestão de observação de pacientes em UPA, escrito em **Python
stdlib-only** (sem dependências de terceiros), com SQLite e HTTPS autoassinado.

- [**Relatório técnico completo**](relatorio.html)
- [Código-fonte no GitHub](https://github.com/NiloNobre/observaupa)
- [Últimas releases](https://github.com/NiloNobre/observaupa/releases)

## Instalação rápida

### Docker Compose

```bash
gh repo clone NiloNobre/observaupa
cd observaupa
cp .env.example .env
docker compose up -d --build
```

### Linux com systemd

```bash
sudo ./install.sh
```

## Primeiro acesso

| Usuário | Senha inicial |
|---|---|
| `admin` | `admin123` |
| `gestor` | `gestor123` |
| demais perfis | `upa123` |

No primeiro login com a senha inicial, o sistema exige a definição de uma nova
senha (mínimo de 8 caracteres) e bloqueia as demais telas até a troca. O mesmo
vale para usuários criados pelo administrador e para senhas redefinidas por ele.

O banco é criado limpo por padrão (`OBS_SEED_DEMO=0`), sem pacientes, chamados
ou contratos de demonstração. Use `OBS_SEED_DEMO=1` apenas em ambiente de teste.

## Documentação

- [README de instalação](https://github.com/NiloNobre/observaupa/blob/main/README-INSTALACAO.md)
- [Relatório técnico](relatorio.html)
