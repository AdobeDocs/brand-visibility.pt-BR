---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# Trechos

## Verificar o status do roteamento no Adobe Brand Visibility {#verify-routing-status-in-ui}

O status do roteamento de tráfego também pode ser verificado na interface do Adobe Brand Visibility. Acesse **Configuração do cliente** e selecione a guia **Configuração da CDN**.

![Implantar otimizações em agentes de IA: concluído](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## Permitir a Otimização na borda por meio de regras de firewall (opcional) {#waf-allowlist-setup}

Se a CDN usar um WAF ou gerenciador de bot:

* Adicione o agente de usuário `*AdobeEdgeOptimize/1.0*` à lista de permissões no seu WAF ou gerenciador de bots para que o serviço Otimização na borda possa buscar o conteúdo da sua origem.
* Se o firewall exigir verificação adicional além do agente do usuário, gere um segredo (por exemplo, `openssl rand -hex 32`) e:
  * Adicione `x-edgeoptimize-fetcher-key` com o segredo em suas regras de roteamento, juntamente com os outros cabeçalhos `x-edgeoptimize-*`.
  * Adicione uma regra do WAF ou do gerenciador de bot para permitir solicitações em que `x-edgeoptimize-fetcher-key` corresponde ao mesmo segredo.
* A Otimização na borda encaminha esse cabeçalho como está — você é o proprietário do ciclo de vida completo da chave.

## Retornar à visão geral {#return-to-overview}

Para saber mais sobre a Otimização na borda, incluindo oportunidades disponíveis, fluxos de trabalho de otimização automática e perguntas frequentes, volte para a [Visão geral da Otimização na borda](/help/dashboards/optimize-at-edge/overview.md).
