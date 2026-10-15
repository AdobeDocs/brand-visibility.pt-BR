---
title: Simplificar conteúdo complexo
description: Saiba como o Adobe Brand Visibility identifica páginas de alto tráfego com textos densos e difíceis de interpretar por agentes de IA e como revisar e implantar textos simplificados com a Otimização na borda.
feature: Opportunities
autotag-review: '2026-07-15T18:04:55.581Z'
TQID: 'https://experienceleague.adobe.com/uMK9qeAGMNrtvR0TYbeg8SIOKlwKf4L5NIE9ZgsJaUw'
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
source-wordcount: '789'
ht-degree: 100%
---

# Simplificar conteúdo complexo

A oportunidade Simplificar conteúdo complexo identifica páginas de alto tráfego em que há texto denso ou complexo que dificulta a interpretação das informações principais pelos agentes de IA. Ela introduz versões mais claras e fáceis de analisar do texto existente, preservando o significado original. Isso ajuda os agentes a analisar, resumir e extrair informações importantes de forma mais confiável.

Para cada URL afetado, você pode revisar sugestões de **Texto aprimorado**, compará-las com **Visualização** e implantá-las com a [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md) para que o tráfego agêntico receba HTML mais nítido sem a necessidade de alterações no sistema de Gerenciamento de conteúdo (CMS).

## Como ela corrige problemas

As correções são aplicadas usando [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md), que:

- Disponibiliza um instantâneo pré-renderizado do HTML para agentes de IA.
- Atualiza a página visível ao agente para que trechos complexos sejam substituídos ou complementados com o **Texto aprimorado**, alinhado à página ativa.
- Funciona na camada CDN (sem alterações no CMS).
- É somente IA — sem impacto para visitantes humanos ou bots de SEO.
- É implantada em minutos, além de ser **totalmente reversível** a partir da interface do Adobe Brand Visibility.

## Como funciona

O Adobe Brand Visibility identifica páginas que recebem alto tráfego agêntico e cujo conteúdo apresenta pontuação abaixo dos limites de legibilidade, sugerindo versões reescritas do texto. Cada página inclui:

**Texto aprimorado**: conteúdo simplificado com base no que já está na página.
**Visualização**: uma comparação do antes e depois do tráfego agêntico.

Os URLs afetados aparecem na tabela **URLs com sugestões** na guia **Sugestões atuais**, onde você pode expandir uma linha para inspecionar cada recomendação.

![URLs com sugestões na seção Sugestões atuais, linha expandida com Texto aprimorado e Visualização](/help/dashboards/opportunities/assets/simplify-complex-content-expand.png)

A tabela **URLs com sugestões** lista páginas em que um conteúdo simplificado ajudaria na compreensão agêntica. As sugestões estão organizadas em **Sugestões atuais**, **Sugestões corrigidas** e **Sugestões ignoradas**. Para cada URL é possível:

- **Expandir a linha** para visualizar as sugestões de **Texto aprimorado** para essa página.
- **Visualizar** a comparação entre o antes e o depois do tráfego agêntico.
- **Marcar como corrigido** se você abordou a oportunidade fora do Adobe Brand Visibility.
- **Ignorar** sugestões que não são relevantes.

**Visualizações** incluem **Sugestões atuais**, **Sugestões corrigidas** (status **Otimizadas** quando implantadas) e **Sugestões ignoradas**. Você pode verificar a implantação em tempo real usando **Visualizar em tempo real** em **Sugestões corrigidas** e reverter a qualquer momento.

Selecione os URLs ou itens de linha com **Texto aprimorado** que deseja enviar usando as caixas de seleção e use **Marcar como corrigido**, **Ignorar sugestões** ou **Implantar otimizações** no cabeçalho do **Plano de oportunidade**. A interface de demonstração também mostra uma contagem de seleção e ações relacionadas com a lista.

![Plano de oportunidade, Sugestões atuais, linha expandida e Implantar otimizações no cabeçalho do plano](/help/dashboards/opportunities/assets/simplify-complex-content-select.png)

### Implantação da otimização

Quando estiver pronto para publicar na borda, clique em **Implantar otimizações**. Uma caixa de diálogo **Implantar na borda** lista os URLs selecionados e os detalhes de otimização. Revise a lista e escolha **Implantar** ou **Cancelar**.

![Caixa de diálogo Implantar na borda](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-dialog.png)

Após uma implantação bem-sucedida, **Implantação concluída** confirma quantas otimizações entraram em produção e informa que os agentes de IA podem levar algum tempo para indexar a atualização. Feche a caixa de diálogo e abra **Sugestões corrigidas** para verificar o status.

![Confirmação de conclusão da implantação](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-confirm.png)

>[!NOTE]
>
>A implantação de otimizações exige a conclusão do processo de integração da Otimização na borda. Se ainda não tiver integrado, clique em **Implantar otimizações** para direcioná-lo para o processo de integração. Para obter detalhes completos sobre como a Otimização na borda funciona, provedores de CDN compatíveis e o processo de integração, consulte a página [Otimizar na borda](/help/dashboards/optimize-at-edge/overview.md).

### Sugestões corrigidas e Visualizar em tempo real

Em **Sugestões corrigidas**, os URLs implantados exibem **Otimizado** na coluna de status. Expanda uma linha para revisar o **Texto aprimorado** e as instruções implementadas.

![Guia Sugestões corrigidas com status Otimizado, texto simplificado expandido, Visualizar em tempo real e Detalhes](/help/dashboards/opportunities/assets/simplify-complex-content-fixed.png)

Clique em **Visualizar em tempo real** na linha para abrir uma exibição somente leitura do **conteúdo da página atual**, conforme fornecido para verificação (incluindo as passagens simplificadas quando aplicadas). Use **Detalhes** para análise.

![Visualizar em tempo real — conteúdo da página atual incluindo texto simplificado para agentes](/help/dashboards/opportunities/assets/simplify-complex-content-view-live.png)

Quando for necessário reverter alterações de borda em massa, selecione as linhas otimizadas usando as caixas de seleção e use a **Reversão** no cabeçalho.

![Sugestões corrigidas com a linha implantada expandida, o status Otimizado e a Reversão no cabeçalho](/help/dashboards/opportunities/assets/simplify-complex-content-rollback.png)

## Reversão

Se você mudar de ideia, poderá reverter qualquer otimização implantada. Na exibição **Sugestões corrigidas**, selecione as linhas otimizadas que deseja reverter e clique em **Reversão** no cabeçalho.

A caixa de diálogo **Reversão** lista as sugestões que serão revertidas, com um breve aviso de que as otimizações implantadas serão revertidas. Confirme a lista e clique em **Reversão** ou **Cancelar**.

![Caixa de diálogo de reversão listando sugestões para reverter](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-dialog.png)

Quando a operação for concluída, um resumo **Revertido com êxito** será exibido; feche-o para retornar ao painel.

![Reversão concluída — Reversão realizada com êxito](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-confirm.png)

## Experimente na demonstração

Explore o fluxo de trabalho Simplificar conteúdo complexo na [demonstração do Frescopa](https://play.bv.now/org/demo-org).
