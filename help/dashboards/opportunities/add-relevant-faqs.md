---
title: Adicionar perguntas frequentes relevantes
description: Saiba como o Adobe Brand Visibility identifica páginas de alto tráfego que não possuem conteúdo estruturado de perguntas e respostas para agentes de IA e como revisar e implementar perguntas frequentes geradas por IA com o recurso Otimizar na borda.
feature: Opportunities
autotag-review: '2026-07-15T16:47:24.291Z'
TQID: 'https://experienceleague.adobe.com/ObmJKEvR9-ovzugCtAsRkcUBemcsMw6cNwizkuKYPcc'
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
source-wordcount: '746'
ht-degree: 100%
---

# Adicionar perguntas frequentes relevantes

A oportunidade Adicionar perguntas frequentes relevantes identifica páginas de alto tráfego que não têm conteúdo de perguntas e respostas estruturado do qual os agentes de IA geralmente dependem ao gerar respostas. Ela apresenta conteúdo relevante de **Perguntas frequentes alinhadas à intenção**, com base no material da sua página atual. Isso ajuda os agentes a associar as perguntas dos usuários ao seu conteúdo de forma mais direta.

Para cada URL afetado, você pode revisar as sugestões de perguntas frequentes geradas pela IA e implantá-las com a [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md) para que o tráfego agêntico receba um contexto de perguntas e respostas mais claro, sem a necessidade de alterações no Sistema de gerenciamento de conteúdo (CMS).

## Como ela corrige problemas

As correções são aplicadas usando [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md), que:

- Disponibiliza um instantâneo pré-renderizado do HTML para agentes de IA.
- Enriquece a página com conteúdo de Perguntas frequentes no HTML recuperado.
- Funciona na camada CDN (sem alterações no CMS).
- É somente IA — sem impacto para visitantes humanos ou bots de SEO.
- É implantada em minutos, além de ser **totalmente reversível** a partir da interface do Adobe Brand Visibility.

## Como funciona

O Adobe Brand Visibility identifica páginas com alto tráfego nas quais não há conteúdo de perguntas e respostas ou nas quais o conteúdo é insuficiente, com base no conjunto de prompts da sua marca. Os URLs afetados aparecem na tabela **URLs com sugestões**, na guia **Sugestões atuais**, onde você pode expandir uma linha para examinar cada recomendação.

![URLs com sugestões sobre Sugestões atuais, linha expandida com prompts de perguntas frequentes e respostas geradas por IA](/help/dashboards/opportunities/assets/add-relevant-faqs-expand.png)

A tabela **URLs com sugestões** lista páginas em que as perguntas frequentes ajudariam na descoberta orientada por IA. As sugestões estão organizadas em **Sugestões atuais**, **Sugestões corrigidas** e **Sugestões ignoradas**. Para cada URL é possível:

- **Expandir a linha** para exibir o conteúdo de perguntas frequentes proposto para essa página.
- **Visualizar** a comparação entre o antes e o depois do tráfego agêntico.
- **Marcar como corrigido** se você abordou a oportunidade fora do Adobe Brand Visibility.
- **Ignorar** sugestões que não são relevantes.

Cada entrada expandida lista os **prompts** das perguntas frequentes, as respostas sugeridas **geradas pela IA**, uma breve **explicação** e as **fontes** vinculadas à página. A tabela também mostra quantas perguntas frequentes são sugeridas por URL e **tráfego agêntico (4 semanas)** para ajudá-lo a priorizar.

Clique em **Visualizar** em uma linha para abrir a visualização da otimização. Ele compara a aparência atual da sua página para o tráfego agêntico com a visualização pós-otimização (por exemplo, o novo bloco **Perguntas frequentes**).

![Visualização das otimizações, comparando a visualização atual do agente com a visualização pós-otimização, incluindo as perguntas frequentes](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-01.png)

Selecione as sugestões de perguntas frequentes que você deseja enviar usando as caixas de seleção das linhas. O rodapé mostra quantos estão selecionados e fornece **Marcar como corrigido**, **Ignorar sugestões** e **Implantar otimizações**.

![Sugestões selecionadas de perguntas frequentes na seção Sugestões atuais com Otimizações de implantação](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-02.png)

### Implantação da otimização

Quando estiver pronto para publicar na borda, clique em **Implantar otimizações**. Uma caixa de diálogo **Implantar na borda** lista os URLs, as perguntas e as respostas que você está prestes a enviar. Revise a lista e escolha **Implantar** ou **Cancelar**.

![Caixa de diálogo Implantar na borda](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-03.png)

Após uma implantação bem-sucedida, **Implantação concluída** confirma quantas otimizações entraram em operação. Feche a caixa de diálogo e abra **Sugestões corrigidas** para verificar o status.

![Confirmação de conclusão da implantação](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-04.png)

>[!NOTE]
>
>A implantação de otimizações exige a conclusão do processo de integração da Otimização na borda. Se ainda não tiver integrado, clique em **Implantar otimizações** para direcioná-lo para o processo de integração. Para obter detalhes completos sobre como a Otimização na borda funciona, provedores de CDN compatíveis e o processo de integração, consulte a página [Otimizar na borda](/help/dashboards/optimize-at-edge/overview.md).

### Sugestões corrigidas e Visualizar em tempo real

Em **Sugestões corrigidas**, os URLs implantados exibem **Otimizado** na coluna de status. Expanda uma linha para revisar o conteúdo de perguntas frequentes em tempo real, use **Detalhes** para análise ou clique em **Visualização em tempo real** para abrir uma exibição somente leitura do **conteúdo da página atual**, conforme fornecido para verificação (incluindo a seção **Perguntas frequentes** inserida).

![Sugestões corrigidas com status Otimizado, Visualizar em tempo real e Reversão](/help/dashboards/opportunities/assets/add-relevant-faqs-fixed.png)

A janela **Visualização em tempo real** mostra a estrutura da página e o texto das Perguntas frequentes apresentados nessa verificação.

![Visualizar ao vivo: conteúdo atual da página, incluindo perguntas frequentes](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-05.png)

## Reversão

Se você mudar de ideia, poderá reverter qualquer otimização implantada. Na visualização **Sugestões corrigidas**, você pode selecionar as linhas otimizadas que deseja reverter e, em seguida, clicar em **Reversão** no cabeçalho.

A caixa de diálogo **Reversão** lista as sugestões que serão revertidas, com um breve aviso de que as otimizações implantadas serão revertidas. Confirme a lista e clique em **Reversão** ou **Cancelar**.

![Caixa de diálogo de reversão listando sugestões para reverter](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-07.png)

Quando a operação for concluída, um resumo **Revertido com êxito** será exibido; feche-o para retornar ao painel.

![Reversão concluída — Reversão realizada com êxito](/help/dashboards/opportunities/assets/add-relevant-faqs-ui-08.png)

## Experimente na demonstração

Explore o fluxo de trabalho Adicionar perguntas frequentes relevantes na [demonstração do Frescopa](https://play.bv.now/org/demo-org).
