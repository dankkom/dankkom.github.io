---
title: "Devlog Quantilica #04 — dezembro/2026: o erro que não faz barulho"
date: 2026-12-22T21:30:00-03:00
author: Komesu, D. K.
slug: devlog-quantilica-04-erro-que-nao-faz-barulho
categories: [Quantilica, Devlog]
tags: [Quantilica, Devlog, Python, R, Dados Abertos, Data Lake, Qualidade de Dados]
description: "Dezembro/2026 na Quantilica: correções que pedem conferência dos dados já coletados, lake com colunas tipadas, SDK oficial em Python e R e cinco coletores novos."
---

> **Novo por aqui?** Leia antes [O que é a Quantilica](/posts/o-que-e-quantilica).

Este número cobre de 26 de novembro a 22 de dezembro. O fio do período são os erros que não avisam: a coleta termina bem, o arquivo existe e o número está errado, ou simplesmente falta. **Se você usa os coletores, comece pela primeira lista.**

---

## O que mudou

### Confira os seus dados

| Pacote e versão | O que estava errado | O que fazer |
|---|---|---|
| `pdet-fetcher` 0.12.2 | Salários e horas do Novo CAGED de agosto e setembro de 2023 multiplicados por 10 a 10.000 | Reconverter esses meses |
| `datasus-fetcher` 0.25.0 a 0.25.3 | Texto acentuado corrompido e UFs sem registro com colunas diferentes das demais | Rodar o `convert`, que regrava o afetado |
| `anp-fetcher` 2.12.1 | Registros inteiros caíam numa coluna só e linhas eram cortadas | Reconverter |
| `anac-fetcher` 0.11.1 a 0.13.0 | Cinco meses de movimentação aeroportuária sem coleta, linhas em duplicidade no lake e planilhas corrompidas convertidas em lixo | Coletar e converter de novo |
| `bcb-sgs-fetcher` 0.16.0 | Série diária interrompida por erro era gravada como completa | Coletar de novo as séries diárias baixadas antes |
| `transparencia-sp-fetcher` 0.3.0 | Março de 2024, 2025 e 2026 nunca era coletado, e um mês podia receber o arquivo de outro | Coletar de novo o histórico |
| `inep-fetcher` 0.12.1 | A limpeza apagava o Parquet recém-gravado do SAEB de 1995 a 2005 | Reconverter esse conjunto |
| `antt-fetcher` 0.5.6 | No `volume-sat`, dias do fim do mês presentes só no JSON ficavam fora do Parquet | Reconverter |
| `quantilica-analytics` 0.20.0 | `mun_6_to_7` errava o código de 9 municípios | Refazer cruzamentos que usam a função |

### Mudanças que pedem ação

**Lake com colunas tipadas.** Datas passam a ser datas, números passam a ser números e muitos nomes de coluna mudam. Quem lê o Parquet precisa reconstruir o lake e ajustar as consultas. A mudança está em `anac-fetcher` 0.14.0, `anp-fetcher` 2.18.0, `antt-fetcher` 0.6.0, `b3-fetcher` 0.7.0, `cvm-fetcher` 0.8.0, `ibge-referencia-fetcher` 0.2.0, `inep-fetcher` 0.15.0, `infosiga-fetcher` 0.6.0, `ipeadata-fetcher` 0.10.0, `ons-fetcher` 0.6.0, `pdet-fetcher` 0.13.1, `rfb-cnpj-fetcher` 0.11.0 e `transparencia-sp-fetcher` 0.5.0.

**SIDRA no PostgreSQL.** O `quantilica-sql` 0.4.0 recria o esquema `ibge_sidra` em modelo estrela, **sem migração**. A primeira carga sobre um esquema antigo para com uma mensagem, e `--recriar` renomeia a tabela antiga antes de criar a nova. Os repositórios `sidra-sql`, `sidra-pipelines`, `bcb-sgs-sql` e `bcb-sgs-pipelines` foram arquivados.

**Nomes e caminhos.**

* `quantilica-core` 0.28.0: o lake padrão sai de `~/data/lake` para `~/.local/share/quantilica/lake`. Quem define `QUANTILICA_DATA_DIR` ou `QUANTILICA_LAKE_DIR` não é afetado.
* Arquivos, pastas ou identificadores mudam de nome em `bcb-microdados-fetcher` 0.9.0, `pgfn-fetcher` 0.5.0, `pdet-fetcher` 0.13.1 e `transparencia-sp-fetcher` 0.5.0. Scripts que procuram os nomes antigos precisam de ajuste.

### Novidades

**SDK oficial da API.** O [`quantilica-sdk`](https://github.com/Quantilica/quantilica-sdk) 0.5.0 está no PyPI, e o pacote R `quantilica` 0.4.0 tem release no GitHub. Cobrem séries, consultas em lote, busca, divulgações e painéis, com chave de API.

```bash
uv add quantilica-sdk
```

```python
from quantilica.api import Quantilica

q = Quantilica(api_key="sua-chave")
obs = q.series("bcb:433").observations(start="2024-01-01")
```

**Cinco coletores novos**, todos na versão 0.1.0:

* `aneel-fetcher`: dados abertos da ANEEL;
* `camara-fetcher`: dados abertos da Câmara dos Deputados;
* `ibge-referencia-fetcher`: territórios, malhas e CNAE;
* `inpe-fetcher`: focos de queimadas;
* `siconfi-fetcher`: relatórios contábeis e fiscais dos entes da federação.

Entre os que já existiam, o `anac-fetcher` 0.14.0 passa a coletar as tarifas aéreas domésticas e internacionais.

---

## O que aprendi

### 1. Falha silenciosa precisa virar erro

No CAGED, o leitor deduzia o formato decimal pelo separador de campo e apagava o ponto. Nada quebrava: a conversão terminava e o salário saía multiplicado.

O mesmo risco apareceu ao tipar as colunas da ANP. Parte das quantidades de 2017 vinha num formato que o contrato não reconhecia e anulava, e o limite de tolerância da coluna, de 3%, escondia a perda: o total de derivados líquidos vendidos no ano ficava em 13,5 mil m³, contra 116 mil m³ de fato. Esse foi corrigido antes de a versão sair, mas mostra que um limite de tolerância também pode esconder erro.

Várias correções do período seguem a mesma direção: o que antes era aviso, ou nem isso, agora é erro. O custo é que coletas e conversões que "passavam" podem passar a parar, e alguém precisa olhar.

### 2. "Conferido agora" é diferente de "baixado agora"

Quando um download saía idêntico ao arquivo já guardado, nenhuma versão nova era criada, o que está certo. Mas também não ficava registro de que o conteúdo tinha sido conferido, e a rodada seguinte baixava os mesmos bytes outra vez. O problema pesa em fontes que não informam a data do arquivo, como a ANP. O `quantilica-core` 0.37.0 passou a gravar essa conferência (`verified_at`), e a 0.37.1 cobriu o caso de endereço redirecionado.

---

## Uma citação

Em 9 de dezembro, o Belém.com.br publicou [Varejo do Pará recua enquanto Brasil registra estabilidade](https://belem.com.br/noticia/21080/varejo-para-brasil-outubro-2026), com o gráfico creditado a **"IBGE/SIDRA 8880, reproduzido por Quantilica"**. A própria matéria avisa que não pôde confirmar a extração direta no SIDRA. Gosto de ver o crédito nomear a fonte primária e o caminho até o número.

---

## Próxima quinzena

A virada do ano. Em janeiro, os arquivos de 2027 ainda não existem em várias fontes, e coletores como `cvm-fetcher`, `inmet-fetcher` e `comex-fetcher` já foram ajustados para tratar isso como "ainda não publicado", e não como falha. Vai ser o primeiro teste de verdade.

---

## Nesta série

* [O que é a Quantilica](/posts/o-que-e-quantilica) (pilar evergreen)
* [Devlog #01 — Visão geral e setembro/2026](/posts/devlog-quantilica-01-visao-geral)
* [Devlog #02 — Outubro/2026: quando o dado parece certo e está errado](/posts/devlog-quantilica-02-dado-certo-que-esta-errado)
* [Devlog #03 — Novembro/2026: SIDRA de ponta a ponta](/posts/devlog-quantilica-03-sidra-ponta-a-ponta)
* **#04 — Dezembro/2026: o erro que não faz barulho** (este post)

---

*Baseado em fontes públicas: changelogs e releases no GitHub, pacotes no PyPI e a matéria do Belém.com.br. Versões referem-se ao estado em 22/12/2026.*
