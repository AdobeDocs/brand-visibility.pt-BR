---
title: Tráfego de referência
description: Saiba como usar o painel Tráfego de referência para ver como visitantes chegam ao seu site a partir de plataformas externas, citações de IA e links de referência.
feature: Referral Traffic
autotag-review: '2026-07-15T18:05:26.973Z'
TQID: 'https://experienceleague.adobe.com/L1Aqqdbs-aPaX0Qj0ekHaQHjx0713gZfY740wIwAtRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: e3c08d81-9e25-4503-9df5-8dd1f489aa99
    internal-label: Referral traffic
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 4a47e88d009cd24d87cd9940ca4278ec10cf7026
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 97%
---

# Tráfego de referência

O Tráfego de referência mostra como os visitantes chegam ao site a partir de plataformas externas, citações de IA e links de referência. Ele rastreia e analisa fontes de tráfego, padrões de referência e métricas de conversão de plataformas e sites externos. Isso ajudará você a entender quais fontes, regiões e páginas direcionam o tráfego mais engajado. <!--Data is sourced from the CDN logs, a privacy-preserving source that does not capture personal user data.--> Também há filtros personalizáveis para ajudar você a refinar os dados exibidos.

Navegue até **Tráfego de referência** e selecione o site para o qual deseja visualizar os insights do Tráfego de referência de LLM.

![Tráfego de referência: seletor de sites (experiência centrada na marca)](/help/assets/brand-centric-experience/referral-traffic-dashboard.png)

>[!NOTE]
>Por padrão, este painel cria insights de tráfego dos **logs da CDN**. Se sua organização estiver em uma oferta paga, você poderá conectar o **Adobe Analytics** ou o **Google Analytics 4**(GA4) para adicionar dados que medem a descoberta orientada por IA e o engajamento no site. Estes dados estão disponíveis na guia **Impacto nos negócios**. Observe que, sem a integração com o Adobe Analytics ou o GA4, a guia não é preenchida. Nesse sentido, consulte [Integração com o Adobe Analytics](/help/dashboards/adobe-analytics-integration.md) ou [Integração com o Google Analytics](/help/dashboards/google-analytics-integration.md) para obter mais detalhes.

<!-- -->

>[!NOTE]
>Você também pode conectar o **Customer Journey Analytics** (CJA) para preencher a guia **Impacto nos negócios** depois que o CJA for habilitado para a sua organização. Consulte [Integração do Customer Journey Analytics](/help/dashboards/customer-journey-analytics-integration.md) para obter mais detalhes.

<!-- ![Referral Page](/help/dashboards/assets/referral-traffic.png)-->

Esta página detalha o seguinte:

* [Configuração](#setup)
* [Filtros](#filters)
* [Desempenho geral de referência](#overall-performance)
* [Principais URLs de referência](#top-referrals)
* [Detalhes do tráfego de referência](#traffic-details)

## Configuração {#setup}

No primeiro logon, o painel Tráfego de referência pode aparecer em branco. Para exibir os dados, você deve configurar o Encaminhamento de logs da CDN.

Você pode adicionar informações de encaminhamento de logs da CDN acessando **Gerenciamento de marcas** e clicando no rótulo **CDN**.

<!-- **Customer Configuration (classic experience):** Configure [CDN log forwarding](/help/dashboards/customer-configuration.md#cdn-configuration) by selecting **Go To Configuration**.-->

<!--![Referral Setup](/help/dashboards/assets/referral-setup1.png)-->

<!--
1. Select your Source (either CDN logs or AEM Operational Telemetry).
2. Enter a primary contact email.
3. Click **Request activation** to enable data ingestion. Hiding this until confirmation from PM
-->

Uma vez ativado, o painel será preenchido com métricas de tráfego de referência.

## Filtros {#filters}

Na parte superior da página, é possível aplicar filtros para refinar a visualização. Os filtros escolhidos afetarão **todas** as seções presentes no painel. Você pode personalizar o seguinte:

* **Intervalo de datas**: selecione o intervalo de tempo dos dados exibidos. Por exemplo, as últimas 4 semanas. Também é possível personalizar o período selecionando a opção **Semanas personalizadas**.
* **Plataforma**: escolha uma fonte de tráfego específica, como Google, OpenAI ou redes sociais.
* **Intenção da página**: filtre o tráfego de referência por intenção do usuário.
* **Origem do canal**: filtre pela origem do canal. As opções incluem: LLMs, canais de referência orgânica, pagos ou mistos.
* **Tipo de dispositivo**: analise o tráfego pelo tipo de dispositivo do visitante: desktop, dispositivo móvel ou todos os dispositivos.
* **Região**: visualize padrões de referência em diferentes regiões.

Após selecionar o filtro desejado, clique em **Aplicar filtros** para aplicar a seleção ao painel.

## Desempenho geral de referência {#overall-performance}

O painel destaca o desempenho geral da referência ao exibir as métricas principais, incluindo:

* **Tráfego de referência de LLM** - O tráfego total de usuários humanos que clicaram em links de citação ou anúncios em respostas geradas por IA.
* **Taxa de consentimento**: a porcentagem de visitantes que aceitam um prompt de consentimento.
* **Taxa de rejeição**: a porcentagem de sessões de fontes de referência que não tiveram eventos de engajamento.

Além das métricas de desempenho gerais apresentadas acima, há três painéis adicionais que mostram a distribuição do tráfego em diferentes mercados, fontes de referência e categorias de intenção de página <!-- the **Top Regions** panel breaks down traffic by geography. Meanwhile, the **Top Referral Sources** panel shows the platforms driving the most visits. Trend indicators for the metrics show how these values are changing over time compared to the previous period.-->

<!--
## Top Referral URLs {#top-referrals}

The Top Referral URLs list surfaces your site's most visited pages from referrals.

![Top Referral URLs](/help/dashboards/assets/top-url.png)
-->

## Detalhes de fontes de referência e Análise de desempenho do URL {#traffic-details}

As tabelas Detalhes das fontes de referência e Análise de desempenho do URL ajudam a avaliar o volume de tráfego e a qualidade. Clique em cada guia para obter mais detalhes:

![Detalhes do tráfego de referência](/help/dashboards/assets/traffic-details.png)

>[!BEGINTABS]

>[!TAB Detalhes das fontes de referência]

A visualização Detalhes das fontes de referência detalha o tráfego proveniente de diferentes plataformas, como OpenAI, Microsoft, Google e Perplexity. Ela exibe métricas principais como visitas, taxa de rejeição e tipo de canal, ajudando você a entender quais fontes de IA e pesquisa estão direcionando o tráfego mais engajado para o site.

* **Origem**: a origem do tráfego de referência.
* **Visitas**: o número total de visitas de cada origem.
* **Taxa de rejeição**: a porcentagem de sessões da fonte de referência que não tiveram eventos de engajamento.
* **Canal**: o canal da origem: orgânico, pago ou ambos.

>[!TAB Análise de desempenho do URL]

A visualização Análise de desempenho do URL classifica as páginas com melhor desempenho com base no volume do tráfego de referência de LLMs e outras fontes. Ela destaca métricas como tráfego, taxa de rejeição, taxa de consentimento e intenção da página, ajudando a identificar quais páginas atraem e retêm os visitantes mais engajados com as referências promovidas pela IA. A tabela tem um campo de pesquisa para acesso rápido aos tópicos.

>[!ENDTABS]

Em ambas as tabelas, você pode usar a opção **Exportar** para baixar a tabela em .csv e compartilhar os insights com a sua equipe ou incluir as tabelas em relatórios executivos. Além disso, ambas as tabelas permitem personalizar quais métricas são exibidas clicando no botão **Configurar colunas**.
