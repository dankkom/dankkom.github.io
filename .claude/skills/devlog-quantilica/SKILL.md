---
name: devlog-quantilica
description: Escrever e publicar o Diário de Desenvolvimento Quantilica (Devlog) no blog Hugo dkko.me, em edições quinzenais que saem só quando há algo relevante. Use ao decidir, redigir, revisar ou publicar qualquer post da série Devlog Quantilica.
---

# Devlog Quantilica — Skill de Publicação Quinzenal

Série em PT-BR, com cadência **quinzenal, publicada só quando houver algo
relevante**. Não há edição obrigatória: quinzena sem novidade não gera post,
e a numeração (`#NN`) só avança com post publicado.

Convenção de pasta:
`content/posts/YYYYMMDD-devlog-quantilica-NN-slug-curto/index.md`, com a data
de publicação. Pilar evergreen: `content/posts/20260925-o-que-e-quantilica/index.md`.

## Passo 0 — Decidir se há edição

Publicar só se o período (a quinzena) tiver ao menos um item relevante:

* lançamento de pacote público com mudança que afeta quem usa (quebra de
  compatibilidade, nova fonte, nova capacidade);
* correção que muda o resultado de dados já coletados (o caso que mais vale
  registrar);
* mudança de layout, nome ou forma de atualização de uma fonte.

Versões de manutenção sem efeito para o usuário não contam. Se nada passar
no critério, não escrever: responder ao autor em uma linha e parar.

## Passo 1 — Apurar só de fontes públicas

Permitido: `docs.quantilica.com`, GitHub Releases públicas, pacotes no
PyPI/índice Quantilica, o próprio blog.

Só **versões de pacotes públicos** entram em "O que mudou": nome, versão e
uma frase sobre o efeito. Não copiar bullets de changelog nem listar
mudanças internas de cada release.

**Proibido citar, linkar ou descrever:** `planning/`, `knowledge/`,
`infra/` (scripts, crons, logs, `runs.csv`), VPS/servidores, horários de
sincronização, apps privados (versões, codenames de sub-apps, stack,
deploy, healthchecks, portal e workers), processos internos (ADRs, gates,
skills, pilots), contagens internas (nº de planos, notas, fatos), arquivos
`.env`/credenciais.

Regra prática: se a informação só existe dentro de um repositório privado,
ela não entra no post — mesmo que seja verdadeira.

## Passo 2 — Escrever no archetype

```bash
hugo new --kind devlog posts/YYYYMMDD-devlog-quantilica-NN-slug-curto/index.md
```

Título no formato `Devlog Quantilica #NN — <período>: <tema>`, por exemplo
`1ª quinzena de dezembro/2026`.

Estrutura: `O que mudou` (versões públicas relevantes) · `O que aprendi`
(opcional; só com decisão, erro ou trade-off real) · `Próxima quinzena`
(gancho curto, se houver algo concreto). Terminar atualizando `Nesta série`.

Todo devlog linka o pilar na abertura:
`[O que é a Quantilica](/posts/o-que-e-quantilica)`.

Tamanho proporcional ao que houve. Edições curtas são normais; não encher
para bater um número de palavras.

## Passo 3 — Self-review de vazamento

Antes do build, rodar contra o arquivo novo (adicionar termos se surgirem
novos codenames internos):

```bash
grep -rniE '\b(planning|knowledge|VPS|crontab|cron|runs\.csv|AGENTS|bootstrap|doctor|systemd|gunicorn|venv|Flamingo|Alpaca|Fish|Hedgehog|Sloth|deploy\.sh|APP_VERSION|Telegram|Umami|fetch\.toml|manifest\.toml|Cloudflare|WASM|workspace|portal|workers)\b' content/posts/<pasta-nova>/index.md || echo LIMPO
```

Qualquer match precisa ser reescrito em termos públicos ou removido.
Atenção a falsos positivos (`cron` em "sincronizadas", `fetch.toml` em
pipelines documentados publicamente) — julgar cada linha.

## Passo 4 — Verificar fatos e build

Cada afirmação com número (versão, data, contagem, tempo medido) precisa de
fonte pública conferida antes do build. Não afirmar o que o código não faz:
rodar ou ler o trecho relevante.

```bash
hugo --gc --minify
```

Armadilha conhecida: `date` no futuro (fuso UTC) faz o Hugo **excluir** o
post do build sem erro. Se a pasta não aparecer em `public/posts/`,
rebuildar com `--buildFuture` para confirmar o diagnóstico e então corrigir
a data para um horário já passado (ex. `09:00:00-03:00`).

Se o build falhar por outro post, não ignorar: confirmar que a falha é
anterior ao post novo e reportar ao autor antes de mexer nele.

## Passo 5 — Commit seletivo; push só com confirmação

O repo costuma ter posts untracked alheios. **Nunca `git add -A`.**

```bash
git add content/posts/<pasta-nova>/
git commit -m "feat: Devlog Quantilica #NN — <período>"
```

O push publica no blog (deploy automático via `.github/workflows/hugo.yaml`,
Pages) e leva junto qualquer commit local ainda não publicado. Antes do push,
confirmar com o autor e listar os commits que subirão. Depois, acompanhar com
`gh run list --limit 1` e informar a URL final `https://dkko.me/posts/<slug>`.
