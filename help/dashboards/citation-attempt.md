---
title: Tentativas de citação
description: Saiba como as sugestões de Tentativas de citação ajudam a identificar as lacunas da Biblioteca de prompts, recomendando prompts para páginas que os sistemas de IA já estão citando.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%

---


# Tentativas de citação

As sugestões de Tentativas de citação ajudam a identificar lacunas na Biblioteca de solicitações, recomendando solicitações de páginas que os sistemas de IA já estão acessando como possíveis fontes de citação.

Em vez de decidir manualmente quais prompts rastrear, o Adobe Brand Visibility analisa a atividade de tentativa de citação do painel Tráfego do agente para identificar páginas que já são relevantes para os sistemas de IA. Em seguida, ele gera sugestões de solicitação com base no conteúdo dessas páginas, ajudando você a expandir sua cobertura de solicitação onde é mais importante.

## Como funcionam as sugestões da Tentativa de Citação {#how-it-works}

O Adobe Brand Visibility gera sugestões de Tentativas de Citação usando um fluxo de trabalho de quatro etapas.

### Identificar páginas de alto sinal {#identify-high-signal-pages}

O Adobe Brand Visibility analisa a atividade de tentativa de citação para identificar páginas que os sistemas de IA acessam consistentemente como possíveis fontes ao gerar respostas.

Em vez de analisar a atividade a partir de um único momento, a análise se concentra em páginas que mostram atividade de citação consistente ao longo do tempo, garantindo que as sugestões sejam baseadas em envolvimento significativo com a IA.

### Analisar conteúdo de página {#analyze-page-content}

Para cada página qualificada, o Adobe Brand Visibility analisa o conteúdo da página para compreender:

* Sobre o que se trata a página.
* O tipo de conteúdo, como um produto, recurso, suporte ou página de hub.
* A intenção do usuário principal para a qual a página foi projetada.

Essas informações ajudam a gerar prompts que refletem com precisão a finalidade e o conteúdo da página.

### Verificar cobertura de prompt existente {#check-existing-coverage}

Antes de gerar novas sugestões, o Adobe Brand Visibility compara cada página com a Biblioteca de Prompts existente.

Se a página já estiver adequadamente representada por um ou mais prompts configurados, nenhuma nova sugestão será gerada. As páginas que não estão suficientemente cobertas são identificadas como lacunas de cobertura e se tornam candidatas para novas sugestões rápidas.

### Gerar sugestões de solicitação {#generate-prompt-suggestions}

Para cada lacuna de cobertura, o Adobe Brand Visibility gera prompts com base no conteúdo da página e no público-alvo pretendido.

Os prompts gerados são:

* Fundado no conteúdo da página.
* Revisado em relação à qualidade e relevância.
* Marcado para remover prompts duplicados ou muito semelhantes.
* Marcados com a categoria e o tópico ou subcategoria apropriados.
* Acompanhado por uma explicação descrevendo por que o prompt foi recomendado.

## Revisar sugestões da Tentativa de Citação {#review-suggestions}

Navegue até **Gerenciamento de Solicitação** > **Estratégia de Solicitação** e selecione o filtro **Tentativa de Citação**.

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

O raciocínio ajuda a explicar por que o Adobe Brand Visibility selecionou o URL de destino para geração de prompt.

![Fila de Estratégia de Aviso filtrada por Tentativa de Citação, mostrando um cartão de lacuna de cobertura com URL de direcionamento e coluna de raciocínio](/help/dashboards/assets/citation-attempt-suggestions.png)
