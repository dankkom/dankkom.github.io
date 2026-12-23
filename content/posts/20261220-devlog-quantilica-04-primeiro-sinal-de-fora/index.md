---
title: "Devlog Quantilica #04 — Dezembro/2026: o primeiro sinal de fora"
date: 2026-12-20T20:30:00-03:00
author: Komesu, D. K.
slug: devlog-quantilica-04-primeiro-sinal-de-fora
categories: [Quantilica, Devlog]
tags: [Quantilica, Devlog, Python, Dados Abertos, IBGE, SIDRA, Qualidade de Dados]
description: "Dezembro/2026 na Quantilica: uma redação citou o portal como fonte de uma tabela do SIDRA, e a captura do IPCA de novembro saiu 13 minutos depois da divulgação."
---

> **Novo por aqui?** Leia antes [O que é a Quantilica](/posts/o-que-e-quantilica).

## O mês em uma frase

Até novembro, a Quantilica era um ecossistema que eu construía e media por dentro: fontes, coletas, versões. Em dezembro, pela primeira vez, deu para medir **por fora**: uma redação citou o portal como fonte.

---

## O sinal: citado numa redação

Em 9 de dezembro, o Belém.com.br (Portal Belém) publicou a matéria [Varejo do Pará recua enquanto Brasil registra estabilidade](https://belem.com.br/noticia/21080/varejo-para-brasil-outubro-2026), de Thaís Raquel de Moraes, sobre a divulgação do IBGE do dia anterior. O dado do Pará, uma variação mensal de −0,3% em outubro, vem da tabela 8880 do SIDRA reproduzida pela Quantilica. O gráfico da matéria traz o crédito **"IBGE/SIDRA 8880, reproduzido por Quantilica"**.

Três coisas me chamaram a atenção:

* **O crédito diz as duas coisas.** A fonte primária é o IBGE, e a Quantilica aparece como o caminho até o número, que é o papel que o [portal](/posts/portal-quantilica) pretende ter.
* **A matéria diz de onde veio o dado.** Ela avisa que os valores estaduais foram reproduzidos da tabela 8880 e que não foram extraídos diretamente do SIDRA naquela rodada. É a fonte secundária declarada como tal, que é o que se espera de quem cita.
* **Só a encontrei depois.** A matéria foi publicada em 9/12 e foi detectada na verificação de 19/12. Fora da linha de base de rastreamento de 10/12, é a primeira citação de terceiros que registro.

## O que tornou o sinal possível

A citação não apareceu do nada. O portal já reunia, em dezembro, séries, painéis, análises e ferramentas sobre fontes como o BCB SGS, o IBGE SIDRA, o Resultado do Tesouro Nacional, o Tesouro Direto e o DATASUS, com a origem de cada número à mostra. Esse trabalho foi o assunto do [artigo sobre o portal](/posts/portal-quantilica) e dos [devlogs anteriores](/posts/devlog-quantilica-03-sidra-ponta-a-ponta). A tabela 8880 que a redação usou não é uma vitrine do portal: é uma tabela comum do SIDRA, que estava lá porque o catálogo cobre o SIDRA de ponta a ponta.

### O teste dos 13 minutos

Em 11 de dezembro, o IBGE divulgou o IPCA e o INPC de novembro às 09:00. Às **09:13**, a página de [status das fontes](https://quantilica.com/status) já mostrava a coleta do IBGE–SIDRA concluída, e os dados de novembro estavam nas tabelas do portal. Conferi os valores contra a divulgação do IBGE:

| Índice | Tabela SIDRA | No mês | Em 12 meses |
|---|---|---|---|
| [IPCA](https://quantilica.com/ibge-sidra/tabelas/7060/ipca) | 7060 | 0,36% | 4,82% |
| [INPC](https://quantilica.com/ibge-sidra/tabelas/7063/inpc) | 7063 | 0,41% | 4,89% |

Houve uma ressalva no dia. Pela manhã, os metadados no pé das duas páginas ainda diziam outubro/2026. Na reconferência do fim da tarde, às 18:58, já mostravam 83 períodos, de janeiro/2020 a novembro/2026, sem lacunas. O texto gerado "Sobre esta tabela" ainda citava outubro/2026 (82 períodos). Ou seja, o dado chegou em 13 minutos, mas as partes descritivas da página levaram o dia para acompanhar.

Faz sentido contar isso neste post. Rapidez é o que faz uma redação confiar num dado em dia de divulgação, e uma página que descreve o dado do mês anterior é o tipo de detalhe que alguém de fora percebe.

---

## O que aprendi

### 1. Crédito e proveniência funcionam quando são fáceis de copiar

A matéria do Belém.com.br citou fonte primária, tabela e intermediário. A origem do número aparece na própria página da tabela, o que torna esse formato de crédito o caminho natural. Não cabe a mim decidir como uma redação cita, mas cabe deixar o caminho de uma citação correta curto.

### 2. Metadado atrasado também é erro

O IPCA de novembro estava correto às 09:13, mas a página dizia outubro no pé até o fim do dia. Para quem só lê o texto da página, o dado "não estava lá". Sincronizar o número e a descrição ao mesmo tempo é parte de entregar o dado.

---

## Próximo mês

Não tenho uma lista de promessas para janeiro. O sinal deste mês aponta para um cuidado: deixar crédito e origem visíveis para quem chega de fora. O que entrar de concreto sai no próximo devlog, quando houver algo relevante a registrar.

---

## Nesta série

* [O que é a Quantilica](/posts/o-que-e-quantilica) (pilar evergreen)
* [Devlog #01 — Visão geral e setembro/2026](/posts/devlog-quantilica-01-visao-geral)
* [Devlog #02 — Outubro/2026: quando o dado parece certo e está errado](/posts/devlog-quantilica-02-dado-certo-que-esta-errado)
* [Devlog #03 — Novembro/2026: SIDRA de ponta a ponta](/posts/devlog-quantilica-03-sidra-ponta-a-ponta)
* **#04 — Dezembro/2026: o primeiro sinal de fora** (este post)

---

*Baseado em fontes públicas: a matéria do Belém.com.br e as páginas públicas do portal quantilica.com. Valores referem-se ao estado em 20/12/2026.*
