---
title: "Devlog Quantilica #04 — Dezembro/2026: os primeiros sinais de fora"
date: 2026-12-20T20:30:00-03:00
author: Komesu, D. K.
slug: devlog-quantilica-04-primeiros-sinais-de-fora
categories: [Quantilica, Devlog]
tags: [Quantilica, Devlog, Python, Dados Abertos, IBGE, SIDRA, Qualidade de Dados]
description: "Dezembro/2026 na Quantilica: uma redação citou o portal como fonte de uma tabela do SIDRA e alguém de fora abriu a primeira issue num coletor, corrigida na versão 0.5.6 do antt-fetcher. Mais a captura do IPCA de novembro 13 minutos depois da divulgação."
---

> **Novo por aqui?** Leia antes [O que é a Quantilica](/posts/o-que-e-quantilica).

## O mês em uma frase

Até novembro, a Quantilica era um ecossistema que eu construía e media por dentro: fontes, coletas, versões. Em dezembro, pela primeira vez, deu para medir **por fora**. Uma redação citou o portal como fonte, e alguém que não é da organização abriu uma issue num coletor. Um sinal confirmou o uso. O outro apontou um erro que eu não tinha visto.

---

## O primeiro sinal: citado numa redação

Em 9 de dezembro, o Belém.com.br (Portal Belém) publicou a matéria [Varejo do Pará recua enquanto Brasil registra estabilidade](https://belem.com.br/noticia/21080/varejo-para-brasil-outubro-2026), de Thaís Raquel de Moraes, sobre a divulgação do IBGE do dia anterior. O dado do Pará, uma variação mensal de −0,3% em outubro, vem da tabela 8880 do SIDRA reproduzida pela Quantilica. O gráfico da matéria traz o crédito **"IBGE/SIDRA 8880, reproduzido por Quantilica"**.

Três coisas me chamaram a atenção:

* **O crédito diz as duas coisas.** A fonte primária é o IBGE, e a Quantilica aparece como o caminho até o número, que é o papel que o [portal](/posts/portal-quantilica) pretende ter.
* **A matéria diz de onde veio o dado.** Ela avisa que os valores estaduais foram reproduzidos da tabela 8880 e que não foram extraídos diretamente do SIDRA naquela rodada. É a fonte secundária declarada como tal, que é o que se espera de quem cita.
* **Só a encontrei depois.** A matéria foi publicada em 9/12 e foi detectada na verificação de 19/12. Fora da linha de base de rastreamento de 10/12, é a primeira citação de terceiros que registro.

## O segundo sinal: cobrado num repositório

Em 15 de dezembro, o usuário `pezcodataengineer` abriu a [issue #10 do `antt-fetcher`](https://github.com/Quantilica/antt-fetcher/issues/10), a primeira de alguém de fora da organização em um coletor. O relato é preciso:

* No `volume-sat`, a conversão para o lake decidia se o JSON de tráfego de veículos já estava coberto pelos CSV diários **por par (concessionária, mês)**.
* Quando o CSV diário de outubro de uma concessionária terminava antes do fim do mês, mas o JSON trazia os dias finais, o par `(concessionária, 2026-10)` era tratado como coberto, e **6.616 registros do fim de outubro** ficavam fora do Parquet.
* Dos 719.856 registros do JSON de 3 de novembro, 719.535 coincidiam com os dos CSV diários depois de normalizar a data e o km. A issue verificou isso antes de propor qualquer coisa.
* A proposta: medir a cobertura por **(concessionária, dia)**. O CSV continua prevalecendo nos dias em comum, então não há dupla contagem.

Essa proposta foi o que entrou. A [versão 0.5.6 do `antt-fetcher`](https://github.com/Quantilica/antt-fetcher/blob/main/CHANGELOG.md), de 20 de dezembro, passa a medir a cobertura do JSON por `(concessionária, dia)`. Os dias que só o JSON traz agora entram no Parquet, e o cache de pares sobe de versão, o que invalida automaticamente os caches antigos por mês. A issue foi fechada no mesmo dia.

O par com a seção anterior é o que mais importa para mim. No mesmo mês veio o uso que confirma e o uso que corrige. A citação diz que o dado serve. A issue mostra onde ele ainda não estava completo.

---

## O que tornou os dois sinais possíveis

Nenhum dos dois apareceu do nada. O portal já reunia, em dezembro, séries, painéis, análises e ferramentas sobre fontes como o BCB SGS, o IBGE SIDRA, o Resultado do Tesouro Nacional, o Tesouro Direto e o DATASUS, com a origem de cada número à mostra. Esse trabalho foi o assunto do [artigo sobre o portal](/posts/portal-quantilica) e dos [devlogs anteriores](/posts/devlog-quantilica-03-sidra-ponta-a-ponta). A tabela 8880 que a redação usou não é uma vitrine do portal: é uma tabela comum do SIDRA, que estava lá porque o catálogo cobre o SIDRA de ponta a ponta.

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

### 1. Quem chega de fora vê o que o monitoramento próprio não vê

Meus testes e minhas conferências partem de como eu espero que o dado se comporte. A issue #10 partiu de quem olhou o resultado e fez a conta: contou os registros, comparou os formatos e só então propôs a mudança. O erro era uma regra de cobertura grossa demais, de mês quando devia ser de dia, e só aparece quando alguém compara o JSON com o CSV dia a dia.

### 2. Crédito e proveniência funcionam quando são fáceis de copiar

A matéria do Belém.com.br citou fonte primária, tabela e intermediário. A origem do número aparece na própria página da tabela, o que torna esse formato de crédito o caminho natural. Não cabe a mim decidir como uma redação cita, mas cabe deixar o caminho de uma citação correta curto.

### 3. Metadado atrasado também é erro

O IPCA de novembro estava correto às 09:13, mas a página dizia outubro no pé até o fim do dia. Para quem só lê o texto da página, o dado "não estava lá". Sincronizar o número e a descrição ao mesmo tempo é parte de entregar o dado.

---

## Próximo mês

Não tenho uma lista de promessas para janeiro. Os dois sinais deste mês apontam para o mesmo cuidado: responder bem a quem chega de fora, deixar crédito e origem visíveis e medir a cobertura dos dados pela menor unidade que a fonte permite, o dia no caso do `volume-sat`. O que entrar de concreto sai no próximo devlog, quando houver algo relevante a registrar.

---

## Nesta série

* [O que é a Quantilica](/posts/o-que-e-quantilica) (pilar evergreen)
* [Devlog #01 — Visão geral e setembro/2026](/posts/devlog-quantilica-01-visao-geral)
* [Devlog #02 — Outubro/2026: quando o dado parece certo e está errado](/posts/devlog-quantilica-02-dado-certo-que-esta-errado)
* [Devlog #03 — Novembro/2026: SIDRA de ponta a ponta](/posts/devlog-quantilica-03-sidra-ponta-a-ponta)
* **#04 — Dezembro/2026: os primeiros sinais de fora** (este post)

---

*Baseado em fontes públicas: a matéria do Belém.com.br, a issue #10 e o changelog do `antt-fetcher` no GitHub, e as páginas públicas do portal quantilica.com. Versões e valores referem-se ao estado em 20/12/2026.*
