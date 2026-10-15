---
title: Visão geral do encaminhamento de logs BYOCDN
description: Saiba como encaminhar os logs da CDN do seu provedor para o bloco S3 da Adobe para fins de coleta de dados de tráfego agêntico no Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T18:07:52.453Z'
TQID: 'https://experienceleague.adobe.com/iN1Tm-7j2FTQ1UodWvCZpOSy0FnQEyMkBMZIL9z3t38'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: dd952468-5202-43af-a365-6e0d2e67a703
    internal-label: BYOCDN
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '218'
ht-degree: 100%
---

# Visão geral do encaminhamento de logs BYOCDN {#cdn-log-forwarding}

O encaminhamento de logs para uma CDN gerenciada pelo cliente (BYOCDN) é o processo de enviar os logs de acesso da sua CDN para o bloco do Amazon S3 da Adobe, para que o Adobe Brand Visibility possa coletar e analisar os dados de tráfego agêntico. Sem o encaminhamento de logs da CDN, o painel de controle do [Tráfego agêntico](/help/dashboards/agentic-traffic.md) não pode exibir métricas.

Os guias fornecidos abaixo seguem o mesmo fluxo de trabalho de duas fases:

1. **Integrar no Adobe Brand Visibility**: registre sua CDN na página de [Configuração de CDN](/help/dashboards/customer-configuration.md) para gerar as credenciais do S3 e os detalhes de caminho necessários.
2. **Configurar a CDN**: use esses detalhes para criar um trabalho de encaminhamento de logs (ou carregue logs manualmente) no console do seu provedor de CDN. Para o CloudFront, você pode usar o console ou concluir a configuração de entrega somente com a **CLI da AWS**; consulte[CloudFront (CLI da AWS)](/help/overview/log-forwarding/cloudfront-cli.md).

## Provedores de CDN {#cdn-providers}

Siga o guia correspondente ao seu provedor de CDN.

| Provedor de CDN | Guia |
|---|---|
| Akamai | [Ver guia](/help/overview/log-forwarding/akamai.md) |
| Cloudflare | [Ver guia](/help/overview/log-forwarding/cloudflare.md) |
| CloudFront (console) | [Ver guia](/help/overview/log-forwarding/cloudfront.md) |
| CloudFront (CLI da AWS) | [Ver guia](/help/overview/log-forwarding/cloudfront-cli.md) |
| Fastly | [Ver guia](/help/overview/log-forwarding/fastly.md) |
| Imperva | [Ver guia](/help/overview/log-forwarding/imperva.md) |
| Outro (CDN manual/sem suporte) | [Ver guia](/help/overview/log-forwarding/other.md) |

>[!NOTE]
>
>Se o seu provedor de CDN não estiver listado acima, use o guia **Outro (CDN manual/sem suporte)** que abrange uploads manuais, scripts ad-hoc e qualquer CDN que não seja nativamente aceita.
