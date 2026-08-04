---
title: Mecanismo de medição de impacto
description: Saiba como o mecanismo de medição de impacto valida o impacto real das otimizações implantadas por meio do Opportunity Workspace.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# Mecanismo de medição de impacto

O Mecanismo de medição de impacto valida se uma otimização implantada por meio do Opportunity Workspace realmente melhorou a visibilidade da IA, transformando uma recomendação implantada em um resultado mensurável e verificado.

Para os tipos de oportunidade compatíveis, como **Recuperar Visibilidade do conteúdo**, o Mecanismo de Medição de Impacto mede automaticamente o desempenho da otimização e exibe os principais resultados na Workspace da Oportunidade. Quando uma otimização elegível é implantada, o Adobe Brand Visibility:

1. Registra o desempenho da linha de base antes da implantação da otimização.
1. Implanta a otimização para os URLs selecionados.
1. Mede o desempenho em um período fixo de avaliação.
1. Compara resultados antes e depois da otimização.
1. Gera uma análise de impacto no Opportunity Workspace.

Esse fluxo de trabalho fornece uma experiência de otimização completa desde a recomendação até o impacto mensurável, com o mínimo esforço manual.

![Cartão de estratégia na Opportunity Workspace mostrando os principais resultados e o processo de otimização para uma estratégia de recuperação de Visibilidade do conteúdo concluída](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Resumo de Desempenho mostrando valores de linha de base, pós-otimização e alteração ao lado de um gráfico de Tendência de Taxa de Citação](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Análise detalhada que mostra as métricas do Visibilidade do conteúdo e o detalhamento do Desempenho do Prompt](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabela de principais executores de URL e Novo detalhamento de URLs citado por plataforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Perguntas frequentes

**Quanto tempo as medidas de otimização levam?**

Os experimentos de recuperação de Visibilidades do conteúdo normalmente são concluídos em cerca de duas semanas. Durante esse período, o Mecanismo de medição de impacto avalia continuamente a otimização implantada antes de gerar a análise de impacto.

**Como devo selecionar URLs para otimização?**

Para obter resultados significativos, recomendamos incluir pelo menos 20 URLs do filtro *URLs de Alto Impacto* em cada implantação. O filtro *URLs de alto impacto* identifica as páginas que provavelmente se beneficiarão da otimização. Para a Visibilidade do conteúdo de recuperação, essas são páginas que os agentes de IA têm dificuldade para ler e que têm tráfego de agente suficiente para uma medição confiável.

Um tamanho de amostra maior ajuda a levar em conta a variabilidade natural das respostas da IA e produz resultados mais confiáveis. Para clientes de avaliação, recomendamos implantar o máximo de 50 URLs em uma única implantação, quando possível.

**Preciso usar o filtro de URLs de Alto Impacto para implantar otimizações?**

Não. Você pode otimizar qualquer página. No entanto, as implantações que incluem *URLs de alto impacto* têm mais probabilidade de se qualificar para a medição de impacto e produzir resultados significativos.

**Como a otimização de medida do Mecanismo de Medição de Impacto afeta?**

Quando você implanta uma oportunidade compatível como Recuperar Visibilidade do conteúdo, o Mecanismo de medição de impacto gera automaticamente um conjunto dedicado de prompts de medição personalizados para os URLs selecionados. Esses prompts medem o desempenho atual das páginas antes de serem otimizadas e, em seguida, são executados novamente durante todo o período de pós-otimização para quantificar as alterações nas respostas da IA.

**Onde posso exibir os prompts de medição? Eles contam para a minha cota de Prompt?**

Os prompts de medição usados para o experimento estão disponíveis na Estratégia correspondente no Opportunity Workspace. Esses prompts são criados especificamente para o experimento e permanecem ativos apenas durante o período de medição.

Para garantir uma avaliação imparcial, eles são mantidos separados da Biblioteca de Prompts, não contam para a cota de Prompts e são automaticamente desativados quando o período de medição termina. Isso garante que suas métricas de Presença da marca contínuas não sejam afetadas pelos experimentos.

**Que tipo de insights o Mecanismo de Medição de Impacto fornece?**

Para implantações de Visibilidade do conteúdo de Recuperação, o Mecanismo de Medição de Impacto relata principalmente alterações na Taxa de Citação e na Visibilidade do conteúdo, juntamente com insights adicionais, como URLs de melhor desempenho, URLs recém-citados e prompts que mostraram melhor desempenho. Esses insights estão disponíveis na Estratégia correspondente criada no Opportunity Workspace.

**A análise de impacto fornece informações sobre cada URL na implantação?**

Não. Cada página selecionada é otimizada, mas o Mecanismo de medição de impacto só pode medir páginas com dados suficientes para produzir resultados confiáveis. A análise usa um subconjunto representativo dos URLs implantados para refletir o impacto geral da otimização.

**A sazonalidade pode afetar os resultados da análise?**

Não. O Mecanismo de medição de impacto avalia um conjunto fixo de prompts de medição antes e depois da implantação, garantindo uma comparação de igual para igual. Embora a sazonalidade possa influenciar métricas como tráfego de site ou popularidade de página, ela não afeta a Taxa de citação ou as melhorias de Visibilidade do conteúdo relatadas pela análise de impacto.

**Por que não vejo uma análise de impacto para minha implantação?**

A análise de impacto é gerada somente para implantações qualificadas. Para se qualificar, uma implantação deve:

* Inclua pelo menos 20 URLs do filtro *URLs de Alto Impacto*
* Seja a favor de uma oportunidade compatível, como a Visibilidade do conteúdo de recuperação.

Se esses critérios não forem atendidos, suas páginas ainda estarão otimizadas, mas talvez uma análise de impacto não seja gerada.

**É possível editar minhas páginas durante o período de medição?**

Recomendamos evitar alterações adicionais de conteúdo nas páginas incluídas na implantação durante o período de medição. Manter essas páginas inalteradas ajuda a garantir que qualquer melhoria medida possa ser atribuída com confiança à otimização implantada.
