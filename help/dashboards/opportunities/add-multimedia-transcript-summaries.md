---
title: Adicionar resumos de transcrições de multimídia
description: Saiba como o Adobe Brand Visibility identifica páginas em que informações importantes estão incorporadas em vídeos sem texto legível por máquina e como revisar e implantar resumos de transcrições gerados por IA com o recurso Otimizar na borda.
feature: Opportunities
autotag-review: '2026-07-15T16:47:13.112Z'
TQID: 'https://experienceleague.adobe.com/lsMTVS4cFaGnhZonULQE4MB31bMdkzxoKA62o4IBcz0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 100%
---

# Adicionar resumos de transcrições de multimídia

>[!NOTE]
>
> **Acesso antecipado** — Adicionar resumos de transcrições de multimídia está disponível no Acesso Antecipado. A disponibilidade, a elegibilidade e partes do fluxo de trabalho podem mudar à medida que o recurso amadurece. Entre em contato com a equipe de contas da Adobe em caso de dúvidas sobre o acesso.

A oportunidade Adicionar resumos de transcrição de multimídia identifica páginas em que informações importantes estão em vídeo ou outras mídias, sem transcrições ou resumos de texto curtos que os agentes de IA podem ler. Ela apresenta **resumos de transcrição gerados por IA** com base na mídia e no contexto da página ao redor. Ela ajuda a recuperar informações importantes da marca que, de outra forma, seriam perdidas, tornando o conteúdo multimídia compreensível para os agentes de IA.

Para cada URL afetado, você pode revisar os detalhes da **Correção de conteúdo**, da **Implementação** (por exemplo, o seletor de CSS de destino e a operação) e da **Justificativa** propostos. Em seguida, implante com a [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md) para que o tráfego agêntico receba o HTML enriquecido sem a necessidade de alterações no Sistema de gerenciamento de conteúdo (CMS).

## Como ela corrige problemas

As correções são aplicadas usando [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md), que:

- Disponibiliza um instantâneo pré-renderizado do HTML para agentes de IA.
- Enriquece a página com o texto de resumo da transcrição no HTML que eles recuperam (por exemplo, próximo ao vídeo em linha relevante).
- Funciona na camada CDN (sem alterações no CMS).
- É somente IA — sem impacto para visitantes humanos ou bots de SEO.
- É implantada em minutos, além de ser **totalmente reversível** a partir da interface do Adobe Brand Visibility.

## Como funciona

O Adobe Brand Visibility sinaliza páginas de alto tráfego onde não há texto legível por máquina para a mídia incorporada, com base na sua configuração e estrutura de página. Os URLs afetados aparecem na tabela **URLs com sugestões** na guia **Sugestões atuais**, onde você pode expandir uma linha para inspecionar cada **Correção de conteúdo**, como ela será aplicada e por que ela é recomendada.

Para cada página, você tem:

**Resumo de multimídia** - Resumos estruturados derivados de conteúdo de vídeo.
**Visualização** - Comparação do antes e depois da página.

![URLs com sugestões na seção Sugestões atuais, linha expandida com Correção de conteúdo, Detalhes de implementação e Fundamentação](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-expand.png)

A tabela **URLs com sugestões** lista páginas em que a transcrição ou o texto de resumo ajudaria na descoberta agêntica. As sugestões estão organizadas em **Sugestões atuais**, **Sugestões corrigidas** e **Sugestões ignoradas**. Para cada URL é possível:

- **Expanda a linha** para exibir o texto **Correção de conteúdo**, os detalhes de **Implementação** (incluindo a operação DOM planejada e o seletor de CSS) e a **Fundamentação** para a alteração.
- **Visualizar** a comparação entre o antes e o depois do tráfego agêntico.
- **Marcar como corrigido** se você abordou a oportunidade fora do Adobe Brand Visibility.
- **Ignorar** sugestões que não são relevantes.

É possível editar o texto de correção na linha quando compatível (controle de lápis) e, em seguida, usar as caixas de seleção da linha para selecionar o que implantar. O rodapé mostra quantos estão selecionados e fornece **Marcar como corrigido**, **Ignorar sugestões** e **Implantar otimizações**.

### Implantação da otimização

Quando estiver pronto para publicar na borda, clique em **Implantar otimizações**. A caixa de diálogo **Implantar nna borda** lista os URLs, os seletores e as operações que você está prestes a executar. Revise a lista e escolha **Implantar** ou **Cancelar**.

![Implantar na caixa de diálogo da borda para correções de conteúdo de resumo de transcrição multimídia](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-dialog.png)

Após uma implantação bem-sucedida, **Implantação concluída** confirma quantas otimizações entraram em operação. Feche a caixa de diálogo e abra **Sugestões corrigidas** para verificar o status.

![Confirmação de conclusão da implantação](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-confirm.png)

>[!NOTE]
>
> A implantação de otimizações exige a conclusão do processo de integração da Otimização na borda. Se ainda não tiver integrado, clique em **Implantar otimizações** para direcioná-lo para o processo de integração. Para obter detalhes completos sobre como a Otimização na borda funciona, provedores de CDN compatíveis e o processo de integração, consulte a página [Otimizar na borda](/help/dashboards/optimize-at-edge/overview.md).

### Sugestões corrigidas e Visualizar em tempo real

Em **Sugestões corrigidas**, os URLs implantados exibem **Otimizado** na coluna de status. Expanda uma linha para revisar os detalhes de **Correção de conteúdo**, **Implementação** e **Fundamentação** em tempo real. Além disso, você pode usar **Detalhes** para análise ou a **Visualização em tempo real**, onde disponível, para confirmar o tráfego agêntico que recebe.

![Sugestões corrigidas com status Otimizado, Correção de conteúdo expandido e Reversão](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-fixed.png)

Para reverter em massa, selecione as linhas otimizadas usando as caixas de seleção e use **Reversão** no cabeçalho.

![Sugestões corrigidas com linhas selecionadas antes da Reversão](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-select-in-fixed.png)

## Reversão

Caso mude de ideia, você pode reverter uma otimização já implantada. Em **Sugestões corrigidas**, selecione as linhas a serem revertidas e clique em **Reversão**.

A caixa de diálogo **Reversão** lista as sugestões que serão revertidas e avisa que as otimizações implantadas serão removidas do caminho ativo para o tráfego agêntico. Confirme e clique em **Reversão** ou **Cancelar**.

![Caixa de diálogo de reversão listando sugestões para reverter](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-dialog.png)

Quando a operação for concluída, um resumo **Revertido com êxito** será exibido; feche-o para retornar ao painel.

![Reversão concluída — Reversão realizada com êxito](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-confirm.png)

## Experimente na demonstração

Explore o fluxo de trabalho Adicionar resumos de transcrição de multimídia na [demonstração do Frescopa](https://play.bv.now/org/demo-org).
