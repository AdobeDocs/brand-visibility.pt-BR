---
title: Mecanismo de medição de impacto
description: Saiba como o Mecanismo de medição de impacto valida o impacto real das otimizações implantadas por meio do espaço de trabalho Oportunidade.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 100%
---

# Mecanismo de medição de impacto

O Mecanismo de medição de impacto valida se uma otimização implantada por meio do espaço de trabalho Oportunidade realmente melhorou a visibilidade de IA, transformando uma recomendação implantada em um resultado mensurável e garantido.

Para os tipos de oportunidade compatíveis, como **Recuperar visibilidade do conteúdo**, o Mecanismo de medição de impacto mede automaticamente o desempenho da otimização e exibe os principais resultados no espaço de trabalho Oportunidade. Quando uma otimização elegível é implantada, o Adobe Brand Visibility:

1. Captura o desempenho de base antes da implantação da otimização.
1. Implanta a otimização nos URLs selecionados.
1. Mede o desempenho em um período fixo de avaliação.
1. Compara resultados antes e depois da otimização.
1. Gera uma análise de impacto no espaço de trabalho Oportunidade.

Este fluxo de trabalho fornece uma experiência de otimização completa, da recomendação ao impacto mensurável, com o mínimo de esforço manual.

![Cartão de estratégia no espaço de trabalho Oportunidade mostrando os principais resultados e o processo de otimização para uma estratégia Recuperar visibilidade do conteúdo concluída](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Resumo de desempenho mostrando valores de base, pós-otimização e alteração, ao lado de um gráfico de tendência de Taxa de citação](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Análise detalhada que mostra as métricas de visibilidade do conteúdo e o detalhamento de desempenho do prompt](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabela de URLs com melhor desempenho e detalhamento de novos URLs citados por plataforma](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Perguntas frequentes

**Quanto tempo levam as medições de otimização?**

Os experimentos de recuperação da visibilidade do conteúdo normalmente são concluídos em cerca de duas semanas. Durante esse período, o Mecanismo de medição de impacto avalia continuamente a otimização implantada antes de gerar a análise de impacto.

**Como devo selecionar URLs para otimização?**

Para obter resultados significativos, recomendamos incluir pelo menos 20 URLs do filtro *URLs de alto impacto* em cada implantação. O filtro *URLs de alto impacto* identifica as páginas que têm maior probabilidade de se beneficiarem da otimização. Para a recuperação da visibilidade de conteúdo, essas são páginas que os agentes de IA têm dificuldade para ler e que possuem tráfego agêntico suficiente para uma medição confiável.

Um tamanho de amostra maior considera a variabilidade natural das respostas de IA e produz resultados mais confiáveis. Para clientes de avaliação, recomendamos implantar o máximo de 50 URLs em uma única implantação, quando possível.

**Preciso usar o filtro de URLs de alto impacto para implantar otimizações?**

Não. Você pode otimizar qualquer página. No entanto, as implantações que incluem *URLs de alto impacto* têm mais probabilidade de se qualificar para a medição de impacto e produzir resultados significativos.

**Como o Mecanismo de medição de impacto mede o impacto da otimização?**

Quando você implanta uma oportunidade compatível como Recuperar Visibilidade do conteúdo, o Mecanismo de medição de impacto gera automaticamente um conjunto dedicado de prompts de medição personalizados para os URLs selecionados. Esses prompts medem o desempenho atual das páginas antes de serem otimizadas e, em seguida, são executados novamente durante todo o período de pós-otimização para quantificar as alterações nas respostas da IA.

**Onde posso visualizar os prompts de medição? Esses prompts contam para minha cota de prompts?**

Os prompts de medição usados no experimento ficam disponíveis na Estratégia correspondente dentro do Espaço de trabalho da oportunidade. Esses prompts são criados especificamente para o experimento e permanecem ativos apenas durante o período de medição.

Para garantir uma avaliação imparcial, eles são mantidos separados da Biblioteca de prompts, não contam para a cota de prompts e são automaticamente retirados quando o período de medição termina. Isso garante que suas métricas contínuas de Presença da marca não sejam afetadas pelos experimentos.

**Que tipo de insights o Mecanismo de medição de impacto fornece?**

Para implantações da função Recuperar a visibilidade do conteúdo, o Mecanismo de medição de impacto relata principalmente mudanças na Taxa de citação e na Visibilidade do conteúdo, além de insights adicionais, como URLs com melhor desempenho, URLs recém-citados e prompts que apresentaram melhora no desempenho. Esses insights estão disponíveis na Estratégia correspondente criada no Espaço de trabalho da oportunidade.

**A análise de impacto fornece informações sobre cada URL na implantação?**

Não. Cada página selecionada é otimizada, mas o Mecanismo de medição de impacto só pode medir páginas com dados suficientes para produzir resultados confiáveis. A análise usa um subconjunto representativo dos URLs implantados para refletir o impacto geral da otimização.

**A sazonalidade pode afetar os resultados da análise?**

Não. O Mecanismo de medição de impacto avalia um conjunto fixo de prompts de medição antes e depois da implantação, garantindo uma comparação equivalente. Embora a sazonalidade possa influenciar métricas como o tráfego do site ou a popularidade das páginas, ela não afeta as melhorias na Taxa de citação ou na Visibilidade do conteúdo apresentadas pela análise de impacto.

**Por que não vejo uma análise de impacto para minha implantação?**

A análise de impacto é gerada somente para implantações qualificadas. Para se qualificar, uma implantação deve:

* Inclua pelo menos 20 URLs do filtro *URLs de alto impacto*
* Ser para uma oportunidade compatível, como Recuperar a visibilidade do conteúdo.

Se esses critérios não forem atendidos, suas páginas ainda serão otimizadas, mas uma análise de impacto pode não ser gerada.

**Posso editar minhas páginas durante o período de medição?**

Recomendamos evitar alterações adicionais de conteúdo nas páginas incluídas na implantação durante o período de medição. Manter essas páginas inalteradas ajuda a garantir que qualquer melhoria medida possa ser atribuída com confiança à otimização implantada.
