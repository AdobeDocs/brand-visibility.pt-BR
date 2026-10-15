---
title: Tentativas de citação
description: Saiba como as sugestões de Tentativas de citação ajudam a identificar as lacunas da Biblioteca de prompts, recomendando prompts para páginas que os sistemas de IA já estão citando.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 100%
---

# Tentativas de citação

As sugestões de Tentativas de citação ajudam você a identificar lacunas na Biblioteca de prompts, recomendando prompts para páginas que os sistemas de IA já estão acessando como possíveis fontes de citação.

Em vez de decidir manualmente quais prompts rastrear, o Adobe Brand Visibility analisa a atividade de tentativas de citação no painel de Tráfego agêntico para identificar páginas que já são relevantes para os sistemas de IA. Em seguida, ele gera sugestões de prompts com base no conteúdo dessas páginas, ajudando você a expandir a cobertura de prompts onde isso é mais importante.

## Como funcionam as sugestões de Tentativas de citação {#how-it-works}

O Adobe Brand Visibility gera sugestões de Tentativas de citação usando um fluxo de trabalho de quatro etapas.

### Identificar páginas com sinais fortes {#identify-high-signal-pages}

O Adobe Brand Visibility analisa a atividade de tentativa de citação para identificar páginas que os sistemas de IA acessam consistentemente como possíveis origens ao gerar respostas.

Em vez de analisar a atividade a partir de um único momento, a análise se concentra em páginas que mostram atividade de citação consistente ao longo do tempo, garantindo que as sugestões sejam baseadas em envolvimento significativo com a IA.

### Analisar o conteúdo da página {#analyze-page-content}

Para cada página qualificada, o Adobe Brand Visibility analisa o conteúdo da página para compreender:

* Sobre o que é a página.
* O tipo de conteúdo, como um produto, recurso, suporte ou página de hub.
* A principal intenção do usuário que a página foi criada para atender.

Essas informações ajudam a gerar prompts que refletem com precisão a finalidade e o conteúdo da página.

### Verificar a cobertura de prompts existentes {#check-existing-coverage}

Antes de gerar novas sugestões, o Adobe Brand Visibility compara cada página com a Biblioteca de prompts existente.

Se a página já estiver adequadamente representada por um ou mais prompts configurados, nenhuma nova sugestão será gerada. As páginas que não estiverem suficientemente cobertas são identificadas como lacunas de cobertura e se tornam candidatas a novas sugestões de prompts.

### Gerar sugestões de prompts {#generate-prompt-suggestions}

Para cada lacuna de cobertura, o Adobe Brand Visibility gera prompts com base no conteúdo da página e no público-alvo pretendido.

Os prompts gerados são:

* Baseados no conteúdo da página.
* Revisado em relação à qualidade e relevância.
* Verificados para remover prompts duplicados ou muito semelhantes.
* Identificados com a categoria e o tópico ou subcategoria apropriados.
* Acompanhado por uma explicação descrevendo por que o prompt foi recomendado.

## Revisar sugestões de Tentativas de citação {#review-suggestions}

Navegue até **Gerenciamento de prompts** > **Estratégia de prompts** e selecione o filtro **Tentativas de citação**.

As sugestões são agrupadas por lacuna de cobertura e incluem:

* Um resumo explicando por que a recomendação foi gerada.
* O URL de destino.
* Um ou mais prompts sugeridos.
* Metadados de suporte, incluindo:
  * Categoria
  * Tópico
  * Mercado
  * Intenção
  * Indicador de marca
  * Raciocínio

A justificativa ajuda a explicar por que o Adobe Brand Visibility selecionou o URL de destino para a geração de prompts.

![Fila da Estratégia de prompts filtrada por Tentativa de citação, mostrando um cartão de lacuna de cobertura com URL de destino e coluna de justificativa](/help/dashboards/assets/citation-attempt-suggestions.png)
