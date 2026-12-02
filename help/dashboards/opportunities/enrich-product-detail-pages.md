---
title: Enriquecimento da página de detalhes do produto
description: Saiba como o Adobe Brand Visibility identifica páginas de produtos em que os dados de catálogo estão ocultos dos agentes de IA e como recuperar essa visibilidade usando a otimização baseada em borda e insights de catálogo de produtos viabilizados pelo Adobe Commerce.
feature: Opportunities
autotag-review: '2026-07-15T17:50:18.330Z'
TQID: 'https://experienceleague.adobe.com/UINqU57uqqbNJE3cV6zK56hxCcAmRrMMv-esNEfxqKI'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2d7e602237eaca26edfca66190c0afac2302bcbe
workflow-type: tm+mt
source-wordcount: '1234'
ht-degree: 98%
---

# Enriquecer páginas de detalhes do produto

Os agentes de IA só podem recomendar produtos que compreendam totalmente. Na maioria das vitrines de comércio, as páginas de produtos são projetadas para compradores humanos. Dessa forma, esses produtos dependem de guias renderizadas em JavaScript, painéis expansíveis, assistentes de compras, modais interativos e links para exibir variantes, especificações e recursos dos produtos. Os agentes de IA não analisam em profundidade a Página de detalhes do produto, o que significa que esses dados avançados do produto nunca são vistos pelos rastreadores do LLM que impulsionam a descoberta orientada por IA, mesmo quando são totalmente visíveis para visitantes humanos.

A oportunidade Enriquecer páginas de detalhes do produto identifica páginas de produto no catálogo do Adobe Commerce nas quais existe essa lacuna de visibilidade. Com a tecnologia do Catálogo do Adobe Commerce, ele compara o que os agentes de IA podem acessar na vitrine com os dados completos do produto disponíveis no catálogo e identifica todos os atributos, variantes e a profundidade das características do seu produto que estão ausentes na visualização do agente de IA.

Ele apresenta as seguintes métricas principais de imediato:

- **Páginas de produto** — A lista de todas as páginas de detalhes do produto identificadas com uma lacuna de visibilidade de dados de catálogo.
- **Tráfego agêntico** — O total de visitas e interações em um site iniciadas e orientadas por agentes de IA autônomos (como assistentes ou bots viabilizados por LLM) que atuam em nome dos usuários para descobrir, recuperar ou se envolver com conteúdo.

![Painel Enriquecer páginas de detalhes de produtos](/help/dashboards/opportunities/assets/enrich-product-detail-pages-overview.png)

Esta oportunidade pode ser otimizada com o recurso [Otimizar na borda](https://experienceleague.adobe.com/pt-br/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge). As otimizações são entregues exclusivamente a agentes de IA, sem impacto para visitantes humanos (entrega apenas para bots), aplicadas na camada de CDN, sem necessidade de alterações no CMS ou no catálogo, e podem entrar em vigor em questão de minutos, sem envolvimento de desenvolvedores, tornando essa uma forma rápida e de baixo risco de implantação para grandes catálogos de produtos.

## Como funciona

O Adobe Commerce Catalog Agent lê todos os dados do catálogo de produtos, incluindo: variantes, relacionamentos mais profundos de produtos, atributos, facetas, metadados de categoria e todas as características do produto. Em seguida, compara os dados com o que está realmente acessível aos agentes de IA no PDP da vitrine correspondente. As páginas em que os dados do catálogo estão ocultos dos rastreadores de IA são exibidas na tabela **URLs com sugestões**, priorizadas pelo volume de tráfego agêntico.

Para cada página de produto afetada, o Adobe Brand Visibility fornece:

- **Visualização da análise de IA** — Uma lista completa das informações do catálogo que estão ausentes da visão do agente de IA e por que elas são importantes para a descoberta de produtos orientada por LLMs, incluindo uma lista de pontos de dados recuperáveis, como variantes de produtos, opções de tamanho, especificações de materiais, detalhes de compatibilidade, entre outros.

A correção é aplicada usando [Otimizar na borda](https://experienceleague.adobe.com/pt-br/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge) — o recurso de implantação na borda da Adobe, que fornece um instantâneo HTML totalmente pré-renderizado e compatível com IA para agentes de usuário de LLMs na camada de CDN. Isso recupera todos os dados de catálogo ocultos anteriormente (incluindo variantes de produtos, especificações técnicas e detalhes de recursos) sem tocar no catálogo do Commerce ou na interface visível humana da vitrine.

![Tabela de URLs com sugestões](/help/dashboards/opportunities/assets/enrich-product-detail-pages-suggestions.png)

## URLs com sugestões

A tabela **URLs com sugestões** lista todas as páginas de produtos identificadas que se beneficiam de uma otimização. Para cada URL de produto é possível:

- **Visualizar** para exibir a Análise de IA, incluindo quais informações de catálogo estão ausentes e por que elas são importantes para a descoberta orientada por IA
- **Marcar como resolvido** assim que a otimização for implantada e validada
- **Ignorar** sugestões que não sejam relevantes para a estratégia de merchandising

As sugestões são organizadas em três modos de exibição: **Sugestões atuais**, **Sugestões corrigidas** e **Sugestões ignoradas**. Depois que uma sugestão é implantada, ela passa para Sugestões corrigidas com o status **Otimizado** e a ação **Visualizar em tempo real** para verificar se o enriquecimento está ativo para o tráfego agêntico. Sugestões corrigidas podem ser revertidas a qualquer momento.

## Implantação da otimização

Depois de analisar as sugestões e selecionar as páginas de produtos a serem otimizadas, clique em **Implantar otimizações** para publicar o enriquecimento na borda da CDN. Uma caixa de diálogo de confirmação **Implantar na borda** exibe os URLs dos produtos selecionados, o tipo de otimização e o enriquecimento que está sendo aplicado. Após a implantação, uma tela de confirmação indica quais páginas de produtos foram otimizadas com sucesso.

A otimização é entregue exclusivamente aos agentes de usuário de IA por meio da camada de borda da CDN. Os visitantes humanos continuam vendo a experiência existente da sua vitrine exatamente como antes, sem nenhuma alteração no design da PDP, no desempenho da página ou na experiência da marca.

>[!NOTE]
>
>A implantação de otimizações requer (1) a conexão do Adobe Brand Visibility ao Adobe Commerce e (2) a conclusão do processo de integração da Otimização na borda.

Se a sua instância do Commerce ainda não estiver conectada ao Adobe Brand Visibility, você será direcionado(a) para a configuração da conexão antes de poder aplicar os enriquecimentos. [Saiba mais](../adobe-commerce-integration.md) sobre como conectar o Adobe Commerce na Nuvem ou o Adobe Commerce Optimizer ao Adobe Brand Visibility.

Se ainda não tiver integrado, clique em **Implantar otimizações** para direcioná-lo para o processo de integração. Para obter detalhes completos sobre como a Otimização na borda funciona, provedores de CDN compatíveis e o processo de integração, consulte a página [Otimizar na borda](https://experienceleague.adobe.com/pt-br/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge).

![Caixa de diálogo Implantar na borda](/help/dashboards/opportunities/assets/enrich-product-detail-pages-deploy.png)

## Experimente na demonstração

Veja a oportunidade de Enriquecer páginas de detalhes de produtos em ação usando o ambiente de demonstração do Frescopa.

[Visualizar Enriquecer páginas de detalhes de produtos na demonstração do Frescopa](https://play.bv.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Perguntas frequentes

**Por que os dados do meu catálogo de produtos estão ocultos dos agentes de IA?**

As vitrines do Commerce são criadas para compradores humanos. As características do produto, as variantes, as opções de tamanho, os detalhes do material e outras especificações técnicas geralmente são exibidos por meio de interações orientadas por JavaScript, como guias, painéis recolhíveis, modais pop-up, links e assistentes de compras. Os agentes de IA não analisam toda a profundidade da Página de detalhes do produto, de modo que todos esses dados permanecem invisíveis para os rastreadores de LLMs, mesmo quando estão totalmente presentes no catálogo de produtos. O resultado é que os agentes de IA fazem recomendações de produtos com base em uma fração das informações reais do produto disponíveis.

**Quais tipos de dados de produto essa otimização recupera?**

O Catalog Agent recupera todas as informações de produto disponíveis no catálogo do Adobe Commerce que não estão acessíveis na vitrine para agentes de IA. Isso inclui características dos produtos, relacionamentos, variantes (tamanhos, cores, configurações), especificações técnicas e atributos, detalhes de compatibilidade, metadados de categoria e valores de facetas.

**Essa otimização afetará meus visitantes humanos, bots de SEO ou o desempenho da vitrine?**

Não. Otimizar na borda direciona apenas agentes de usuário de IA. Visitantes humanos e bots de SEO recebem a página do produto original exatamente como antes, sem alterações na experiência, no desempenho de carregamento da página ou no design da vitrine.

**Preciso alterar meu catálogo do Commerce, CMS ou envolver desenvolvedores?**

Não. A otimização é aplicada na camada de borda da CDN e não requer alterações no seu catálogo do Adobe Commerce, implantações de código ou envolvimento de desenvolvedores. Após a integração à Otimização na borda, você pode implantar e reverter enriquecimentos em minutos diretamente pela interface do Adobe Brand Visibility.

**O que acontece se os dados do meu produto forem alterados após a implantação?**

Para a oportunidade Enriquecer páginas de detalhes do produto, o Adobe Brand Visibility usa configurações de cache com TTL baixo para que qualquer atualização de produto no catálogo do Commerce acione uma atualização em minutos. Os agentes de IA sempre receberão os dados mais atualizados disponíveis sobre os produtos.
