---
title: Adicionar índice
description: Saiba como o Adobe Brand Visibility identifica páginas com alto tráfego que não têm uma estrutura de navegação clara para agentes de IA e como revisar e implantar um índice com o recurso Otimização na borda.
feature: Opportunities
autotag-review: '2026-07-15T16:47:42.882Z'
TQID: 'https://experienceleague.adobe.com/x-7FiZKCLMmEfm1x2lQNtfOd4su1MyGLrcAtLnjpaqw'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '626'
ht-degree: 100%
---

# Adicionar índice

A oportunidade Adicionar índice identifica páginas de alto tráfego que não possuem um **Índice** claro nem um guia estrutural, o que dificulta que os agentes de IA analisem a página e mapeiem as consultas dos usuários para as seções corretas. Ela introduz um Índice estruturado com **cabeçalhos vinculados por âncora** que refletem as seções principais da página. Essa estrutura ajuda os agentes a extrair, mapear e citar passagens relevantes de forma mais confiável.

Para cada URL afetado, é possível analisar as entradas sugeridas para o Índice e, em seguida, implementá-las com a [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md), para que o tráfego agêntico receba um contexto de navegação mais claro, sem a necessidade de alterações no Sistema de gerenciamento de conteúdo (CMS).

## Como ela corrige problemas

As correções são aplicadas usando [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md), que:

- Disponibiliza um instantâneo pré-renderizado do HTML para agentes de IA.
- Adiciona um Índice à página.
- Funciona na camada CDN (sem alterações no CMS).
- É somente IA — sem impacto para visitantes humanos ou bots de SEO.
- É implantada em minutos, além de ser **totalmente reversível** a partir da interface do Adobe Brand Visibility.

## Como funciona

O Adobe Brand Visibility identifica páginas com alto tráfego nas quais um **Índice** melhoraria a forma como os agentes de IA navegam pelos títulos e pelas seções. Para cada página, as sugestões são baseadas nos cabeçalhos já existentes na página, de modo que o Índice reflita a estrutura da página.

Os URLs afetados aparecem na tabela **URLs com sugestões** na guia **Sugestões Atuais**.

Em **Sugestões atuais**, para cada URL, você pode:

- **Expandir a linha** para inspecionar o Índice proposto (analisado a partir de títulos da página e apresentado como entradas vinculadas a âncoras).
- **Visualizar** uma comparação do antes e depois.
- **Marcar como corrigido** se você abordou a oportunidade fora do Adobe Brand Visibility.
- **Ignorar** sugestões que não são relevantes.

As sugestões estão organizadas em **Sugestões atuais**, **Sugestões corrigidas** e **Sugestões ignoradas**, em consonância com outras oportunidades da Otimização na borda.

### Implantação da otimização

Quando estiver pronto para publicar na borda, selecione as sugestões do Índice que deseja implantar. O rodapé resume quantos itens estão selecionados e geralmente oferece **Marcar como corrigido**, **Ignorar sugestões** e **Implantar otimizações**.

Clique em **Implantar otimizações**. A caixa de diálogo **Implantar na borda** lista os URLs selecionados e os detalhes da otimização. Revise a lista e escolha **Implantar** ou **Cancelar**.

Após uma implantação bem-sucedida, **Implantação concluída** confirma quantas otimizações entraram em operação. Feche a caixa de diálogo e abra **Sugestões corrigidas** para verificar o status.

>[!NOTE]
>
>A implantação de otimizações exige a conclusão do processo de integração da Otimização na borda. Se ainda não tiver integrado, clique em **Implantar otimizações** para direcioná-lo para o processo de integração. Para obter detalhes completos sobre como a Otimização na borda funciona, provedores de CDN compatíveis e o processo de integração, consulte a página [Otimizar na borda](/help/dashboards/optimize-at-edge/overview.md).

### Sugestões corrigidas e Visualizar em tempo real

Em **Sugestões corrigidas**, os URLs implantados exibem **Otimizado** na coluna de status. Expanda uma linha para revisar o Índice implantado, use os **Detalhes** para as análises, quando disponíveis, ou clique em **Visualização em tempo real** para abrir uma exibição somente leitura do **conteúdo da página atual**, conforme fornecido para verificação (incluindo o **Índice** inserido).

Quando for necessário reverter alterações de borda em massa, marque as linhas otimizadas usando as caixas de seleção e use **Reversão** no cabeçalho.

## Reversão

Caso mude de ideia, você pode reverter uma otimização já implantada. Na exibição **Sugestões corrigidas**, selecione as linhas otimizadas que deseja reverter e clique em **Reversão** no cabeçalho.

A caixa de diálogo **Reversão** lista as sugestões que serão revertidas, com um breve aviso de que as otimizações implantadas serão revertidas. Confirme a lista e clique em **Reversão** ou **Cancelar**.

Quando a operação for concluída, um resumo **Revertido com êxito** será exibido; feche-o para retornar ao painel.
