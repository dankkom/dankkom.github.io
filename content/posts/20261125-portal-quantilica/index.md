---
title: "O portal Quantilica: dados públicos copiados da fonte, com a prova de onde vieram"
date: 2026-11-25T20:00:00-03:00
author: Komesu, D. K.
slug: portal-quantilica
categories: [Quantilica]
tags: [Quantilica, Dados Abertos, Portal, IBGE, Banco Central, DATASUS, Tesouro Nacional]
description: "O que é o portal Quantilica, o que você encontra nele (séries, painéis, análises, ferramentas e status das fontes), como cada coleta fica registrada com SHA-256 e como conferir um número contra a origem."
---

> **Novo por aqui?** Antes de ler, veja [O que é a Quantilica](/posts/o-que-e-quantilica), que explica o ecossistema de coletores.

Eu mantenho o portal [quantilica.com](https://quantilica.com/). Este texto apresenta o que ele faz, o que você encontra nele, de onde vêm os dados e como conferir um número contra o órgão que o publicou. A ideia é que nada precise ser aceito na confiança: cada valor pode ser rastreado até a fonte.

## O que é

O Brasil publica muitos dados abertos. O problema é o que vem depois da publicação. Uma série do Banco Central chega em um formato, uma tabela do IBGE em outro, um conjunto do Tesouro usa outro separador, e um arquivo do DATASUS pode ser reescrito sem aviso, com colunas renomeadas. Quem precisa do número gasta tempo com a limpeza antes de chegar à análise.

O portal existe para encurtar esse caminho. Ele coleta dados de fontes oficiais, padroniza o formato, guarda cada versão e publica os valores como a fonte os divulgou. A página inicial resume a proposta em uma frase: dados públicos do Brasil, com a fonte à vista.

Ele também não é uma fonte primária. A Quantilica não produz dados, não estima valores e não corrige o que o órgão publicou. Quando o portal calcula algo próprio, como um acumulado em 12 meses, marca a série como elaboração da Quantilica e mostra a fórmula.

**Por que visitar.** Em poucos minutos você sai com um número, o arquivo que o originou e a prova de que ambos batem com a publicação oficial. Isso serve para uma notícia que precisa checar um dado, um trabalho que exige reprodutibilidade, uma aula que usa séries reais ou um projeto que precisa de uma base limpa.

## O que você encontra

O portal tem cinco áreas: séries, painéis, análises, ferramentas e o status das fontes. Além delas, há uma busca que cruza tudo.

### Séries

Cada série tem uma página própria, com identificador estável, como `bcb:1` para a cotação do dólar comercial. Na página, você encontra:

* o último valor e a data em que foi publicado, além da variação em 12 períodos, com a máxima e a mínima do intervalo;
* um gráfico com recortes de 1 ano, 5 anos, 10 anos ou o histórico completo, em escala linear ou logarítmica;
* a ficha técnica da série como a fonte a publica: unidade, periodicidade, início, número de observações e situação;
* a documentação do órgão, com a metodologia e a descrição do conceito, quando a fonte a fornece;
* botões para baixar a série em CSV, baixar o período exibido e acessar a API oficial do SGS, quando a série vem dela.

Para a cotação do dólar, por exemplo, a página mostra o valor de 25 de novembro de 2026, com 10.522 observações desde 28 de novembro de 1984. Quem quer o número cru pode baixar o CSV e conferir o mesmo valor no site do Banco Central.

<figure class="aligncenter" style="width:min(100%,46rem) !important;max-width:46rem !important;margin:2rem auto !important;border:none !important;text-align:center;">
  <img style="display:block;margin:0 auto;width:100%;height:auto;" src="fig-busca-tipos.svg" alt="Uma busca por IPCA leva a sete tipos de resultado: séries, painéis, tabelas do SIDRA, contas públicas, títulos do Tesouro Direto, datasets e análises, com 62 resultados no total." loading="lazy">
  <figcaption style="text-align:center;">Figura 1. Uma busca por IPCA, com a contagem de resultados por tipo na consulta de 25/11/2026.
</figure>

A busca cobre séries, painéis, tabelas do SIDRA, títulos do Tesouro Direto, conjuntos de dados e análises em uma única caixa. Uma consulta por "IPCA", por exemplo, devolve mais de 60 resultados em sete tipos diferentes: séries mensais de preços monitorados, painéis da taxa de câmbio real, as tabelas 1737 e 7060 do IBGE, o conjunto de dados do IPCA e análises sobre inflação. Você escolhe o tipo e vê os mais relevantes de cada um.

### Painéis

Os painéis respondem a uma pergunta por vez, com séries oficiais juntas e a fonte de cada número. São 59 painéis, com dados de cinco fontes: principalmente Banco Central (SGS), além do Tesouro Nacional (RTN e Tesouro Direto) e do IBGE (SIDRA).

Alguns exemplos mostram o alcance:

* **Termômetro da Meta Fiscal & Arcabouço**: o resultado primário do Governo Central em 12 meses, em valor e em % do PIB, contra a banda da meta de 2026.
* **Monitor de Política Fiscal × Monetária**: se a política fiscal está em direção oposta à política de juros.
* **Juro Real e Inflação Implícita**: quão restritiva é a política monetária, medida pela diferença entre juro e inflação.
* **Raio-X das Despesas & Rigidez Orçamentária**: quanto da despesa primária é obrigatória e quanto sobra para o gasto discricionário.
* **Termômetro da Inflação**: se a alta de preços está espalhada pelos itens ou concentrada em poucos.
* **Previdência Social (RGPS)**: arrecadação contra benefícios, déficit em % do PIB e a divisão entre clientela urbana e rural.
* **Investidor do Tesouro Direto**: quem é e como se comporta o investidor pessoa física.

Cada painel funciona como uma página de leitura. O Termômetro da Meta Fiscal, por exemplo, abre com um resumo do mês, o acumulado no ano, o acumulado em 12 meses e o resultado em % do PIB. Em seguida vêm os gráficos: o resultado de 12 meses nos últimos 36 meses, a diferença entre receita líquida e despesa, o sinal mês a mês e a conta que leva da receita ao resultado primário. Uma tabela com os últimos 12 meses fecha a leitura.

Os recortes de período são de 1 ano, 2 anos, 5 anos ou tudo. Em cada gráfico há quatro ações: baixar a imagem, baixar o CSV, ver a tabela de dados e, no painel inteiro, baixar em Parquet ou em SVG. O botão de copiar o código permite incorporar o gráfico em outra página.

Também é possível copiar o link do painel. A nota de cada gráfico diz de onde vêm os números, como "Fonte: cálculo da Quantilica a partir de Banco Central (SGS) e Tesouro Nacional (RTN)". Quando o número é do próprio órgão, a nota diz isso.

### Análises

As análises são textos longos, que partem dos dados do portal e mostram as séries e o cálculo. Cada uma tem autoria, data de publicação, tempo de leitura estimado (nas que consultei, entre 15 e 20 minutos) e uma lista de textos relacionados.

O catálogo cobre temas como correção de valores, juros reais, IGP-M, PTAX, PIB trimestral, DATASUS, reprodutibilidade de microdados do SUS, Tesouro Direto e combustíveis. A busca por "IPCA" encontra 24 análises. Um guia como "Corrigir valor pela inflação: IPCA, INPC e IGP-M com exemplos" mostra como usar números-índice oficiais e a convenção de meses da Calculadora do Cidadão. Outro, sobre o DATASUS, compara SIM, SINASC, SIH, SIA e SINAN para decidir qual base usar em cada pergunta.

A regra das análises é mostrar a conta. Quando um texto diz que o juro real está acima de 9%, a série que gerou a conta aparece na página, com a fórmula e o recorte usado.

### Ferramentas

As ferramentas são calculadoras que trabalham com os dados do portal. Todas são gratuitas e não exigem cadastro. As de Tesouro Direto usam as taxas oficiais publicadas pelo Tesouro, e as de correção usam os índices oficiais de inflação.

* **Calculadora de correção monetária**: atualiza um valor histórico pelo IPCA, INPC ou IGP-M e pela Selic acumulada. Mostra o fator acumulado e a conta mês a mês. Serve a quem reajusta aluguel, mensalidade ou pensão, e a quem precisa trazer um valor antigo para o preço de hoje.
* **Marcação a mercado**: estima o ágio ou o deságio de vender um título antes do vencimento, dada uma mudança na taxa de mercado.
* **Duration e convexidade**: calcula a duration de Macaulay, a duration modificada e quanto o preço muda para cada ponto-base de taxa.
* **Comparador de títulos**: põe lado a lado a rentabilidade líquida projetada, com o imposto de renda regressivo e a taxa de custódia da B3.
* **Rendimento líquido**: mostra o que sobra de um título depois do imposto e da custódia, para um prazo de resgate.
* **Simulador de compra mensal**: projeta o patrimônio e os juros acumulados com aportes mensais em um título.
* **Conversor de arquivos .dbc do DATASUS**: descomprime e converte o arquivo para CSV ou DBF no navegador, com WebAssembly. O arquivo não sai do seu computador.

A página de ferramentas traz um aviso que vale repetir: as estimativas são feitas com dados públicos e não substituem a consulta ao contrato, à corretora ou ao órgão que publica o dado.

### Status das fontes

A página de status mostra, para cada fonte, a última coleta bem-sucedida comparada à frequência com que ela costuma ser atualizada. A fonte aparece como **em dia**, **atrasada**, **parada** ou **sem informação**. Só coletas concluídas sem erro contam como atualização.

No dia desta consulta, 18 fontes estavam em dia, nenhuma atrasada ou parada e seis sem informação. A página lista a frequência, a última coleta e o número de execuções dos últimos 14 dias de cada uma.

Isso importa por um motivo simples: se você vai usar um número hoje, precisa saber se a fonte foi atualizada, e não apenas se a página existe. A página também mostra quando algo está fora do ar, em vez de esconder o problema.

## De onde vêm os dados

Um coletor por fonte acessa o endereço público do órgão, baixa o arquivo como foi publicado e o entrega ao processo de ingestão. Quando a fonte oferece um arquivo ou uma API oficial, nada é raspado de páginas intermediárias.

<figure class="aligncenter" style="width:min(100%,46rem) !important;max-width:46rem !important;margin:2rem auto !important;border:none !important;text-align:center;">
  <img style="display:block;margin:0 auto;width:100%;height:auto;" src="fig-fluxo-coleta.svg" alt="Diagrama em cinco etapas: órgão, coletor, bruto com SHA-256, tabelas e portal. Um registro de versões ligado ao coletor evita baixar o que não mudou." loading="lazy">
  <figcaption style="text-align:center;">Figura 2. Caminho de um dado, do órgão ao portal. O registro de versões evita baixar o que não mudou. Descrição do processo conforme a página de metodologia do portal.
</figure>

Antes de baixar, o processo consulta o ledger, um registro com a versão de cada arquivo já coletado. Se a fonte informa tamanho e data iguais aos da última versão guardada, a coleta é dispensada. Isso evita baixar de novo o que não mudou e poupa os servidores dos órgãos.

Depois do download, o arquivo bruto é guardado intacto. Só então ele é convertido para tabelas consultáveis, em Parquet e em banco de dados. Como o bruto fica guardado, a conversão pode ser refeita sem baixar a fonte de novo, o que ajuda quando o formato de conversão muda.

Os coletores são de código aberto. Qualquer pessoa pode ler o código que acessa cada órgão, repetir o caminho e comparar o resultado com o do portal.

## Como cada coleta fica registrada

Essa é a parte que mais diferencia o portal de uma tabela baixada uma vez. Cada coleta que muda um arquivo vira uma nova versão, e a versão anterior não é sobrescrita. Cada versão tem um SHA-256, uma impressão digital de 64 caracteres calculada sobre o conteúdo do arquivo. Se um único byte mudar, a impressão muda por completo.

A página de cada conjunto mostra, para o arquivo registrado: o nome do arquivo, o horário da coleta, o SHA-256 e o endereço de origem. Com isso é possível:

* detectar que a fonte reescreveu um arquivo;
* voltar a uma versão antiga;
* provar qual arquivo foi usado numa análise, e não apenas dizer "usei os dados de tal órgão".

<figure class="aligncenter" style="width:min(100%,46rem) !important;max-width:46rem !important;margin:2rem auto !important;border:none !important;text-align:center;">
  <img style="display:block;margin:0 auto;width:100%;height:auto;" src="fig-sha256-comparacao.svg" alt="Dois textos com um único dígito de diferença, 5,8825 e 5,8826, geram SHA-256 totalmente diferentes; 63 dos 64 caracteres da segunda impressão mudam." loading="lazy">
  <figcaption style="text-align:center;">Figura 3. Um dígito muda, a impressão muda. O exemplo é ilustrativo: os dois textos foram criados para a figura e não correspondem a um arquivo do portal.
</figure>

<figure class="aligncenter" style="width:min(100%,46rem) !important;max-width:46rem !important;margin:2rem auto !important;border:none !important;text-align:center;">
  <img style="display:block;margin:0 auto;width:100%;height:auto;" src="fig-versoes-linha-tempo.svg" alt="Três coletas em sequência: a primeira guarda a versão A; a segunda é dispensada porque o arquivo não mudou; a terceira guarda a versão B e mantém a A." loading="lazy">
  <figcaption style="text-align:center;">Figura 4. Linha do tempo ilustrativa de versões. Os exemplos são esquemáticos e não correspondem a um arquivo específico.
</figure>

Vale ser preciso sobre o alcance da prova. O registro mostra o que o portal copiou naquele momento. Se a fonte reescreve o arquivo todo dia, como acontece com alguns CSVs do Tesouro, a conferência só vale para a coleta daquele dia. Por isso o registro traz o horário da coleta junto da impressão.

## Como conferir um número

A página de metodologia descreve o passo a passo. Você baixa o arquivo na origem, calcula o SHA-256 e compara com o registrado na página do conjunto:

```bash
curl -L -o arquivo-da-fonte.csv "<endereço de origem informado na página do conjunto>"
sha256sum arquivo-da-fonte.csv
```

<figure class="aligncenter" style="width:min(100%,46rem) !important;max-width:46rem !important;margin:2rem auto !important;border:none !important;text-align:center;">
  <img style="display:block;margin:0 auto;width:100%;height:auto;" src="fig-verificacao-fluxo.svg" alt="Três passos: baixar o arquivo na origem, calcular o SHA-256 e comparar com a impressão da página. Iguais indicam o mesmo arquivo; diferentes exigem conferir o histórico." loading="lazy">
  <figcaption style="text-align:center;">Figura 5. Fluxo para conferir um número contra a origem.
</figure>

Compare a impressão calculada com a registrada. Se bater, o arquivo que você tem é o mesmo que o portal copiou. Se não bater, a fonte pode ter republicado o arquivo depois da coleta. Nesse caso, a página do conjunto mostra a versão nova e o histórico, e o ledger indica qual versão você usou.

Para citar um dado, a página sugere citar a fonte primária, a data da coleta e o SHA-256 do arquivo usado. Por exemplo: "Fonte: Banco Central do Brasil (SGS, série 1), via Quantilica (quantilica.com), coleta de 25 nov. 2026." A Quantilica é o caminho até o número, e não a autora dele.

Em trabalhos que precisam ser reproduzíveis, guarde o endereço da página do conjunto e o SHA-256 da versão que você usou. Assim, quem ler o trabalho consegue repetir a conta.

## O que o portal muda, e o que não muda

Nos valores, nada. O portal copia o que a fonte publica, inclusive os erros dela.

A mudança é na forma. Os nomes de colunas são padronizados, os números e as datas ganham tipos corretos, as datas seguem a ISO 8601 e as tabelas são entregues em Parquet, que é mais leve e rápido de consultar. Isso evita a parte mais demorada do trabalho com dados oficiais, que é transformar cada arquivo num formato usável.

Séries derivadas são outra coisa. Quando o portal calcula algo próprio, como um acumulado em 12 meses, um juro real ou um resultado primário em % do PIB, a série aparece com a fórmula descrita e com a marca de elaboração da Quantilica. Assim, o que é dado oficial e o que é cálculo ficam separados, e você sabe onde está cada um.

## O que o portal não garante

Algumas limitações são importantes, e a própria página de metodologia as lista.

**Revisões.** Os órgãos corrigem valores publicados. O portal registra a nova versão, mas uma análise antiga pode ter usado a anterior. O registro de versões diz qual foi.

**Lacunas e falhas.** Se a fonte fica fora do ar, a coleta do dia falha e é tentada de novo no dia seguinte. A página de status e a data de coleta de cada conjunto mostram o que de fato foi copiado.

**Licença.** Os dados pertencem aos órgãos. Nem sempre a licença está no catálogo. Quando a fonte informa, a página do conjunto mostra o órgão emissor e a licença. Confira os termos na origem antes de redistribuir.

**Dados pessoais.** Os microdados do DATASUS e os cadastros do Tesouro Direto chegam anonimizados pelos próprios órgãos. O portal não tenta reidentificar ninguém e mostra contagens por grupo.

**Recomendação.** Os textos e as ferramentas explicam dados. Não são orientação de investimento. As simulações de títulos são estimativas, e a decisão de investir deve passar pela consulta à corretora ou ao órgão que publica o dado.

## Para quem é

O portal foi pensado para quem precisa do número e não quer gastar semanas limpando arquivos. Alguns exemplos de uso:

* **Jornalistas** checam uma cifra antes de publicar. Podem conferir a série, o SHA-256 e a data da coleta, e citar a fonte com a prova.
* **Pesquisadores** reproduzem uma análise com a mesma versão do arquivo. O ledger diz qual foi usada.
* **Estudantes e professores** usam séries reais em aula, com a ficha técnica da série ao lado do gráfico, sem precisar aprender a raspar sites.
* **Desenvolvedores** consomem o CSV diretamente, ou usam a API oficial que a própria página de cada série indica. Os painéis também oferecem Parquet para download.
* **Cidadãos** corrigem um valor pela inflação, simulam um título do Tesouro ou conferem um dado do SUS sem instalar nada.

## Como começar

Se você nunca usou o portal, três passos bastam:

1. Use a busca com um tema, como "IPCA" ou "Selic", e escolha uma série ou um painel.
2. Na página da série, confira a ficha técnica e a data do último dado.
3. Baixe o CSV e, se for citar, copie o SHA-256 da versão registrada.

Se o número vai para um texto ou um trabalho, vale também abrir a metodologia do conjunto e ver se a fonte primária é a mesma que você está citando.

## Código aberto e contato

Os coletores que alimentam o portal são de código aberto. O código da CLI e a documentação do ecossistema estão no [GitHub da Quantilica](https://github.com/Quantilica). Se encontrar uma divergência entre um número do portal e a fonte, escreva para contato@quantilica.com com o endereço da página do conjunto e o SHA-256 que você obteve. É assim que o portal melhora.

---

## Leia também

* [O que é a Quantilica](/posts/o-que-e-quantilica), sobre o ecossistema de coletores por trás do portal.
* [Devlog #02 — Outubro/2026: quando o dado parece certo e está errado](/posts/devlog-quantilica-02-dado-certo-que-esta-errado), sobre erros silenciosos em coletores.
