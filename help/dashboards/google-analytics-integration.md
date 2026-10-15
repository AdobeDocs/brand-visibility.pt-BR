---
title: Integração do Google Analytics
description: Saiba como conectar o Google Analytics 4 ao Adobe Brand Visibility para medir a descoberta orientada por IA, o engajamento de sites e os resultados de negócios no painel Tráfego de referência.
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
    internal-label: Integrations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '1205'
ht-degree: 100%
---

# Integração do Google Analytics

A integração do Google Analytics 4 (GA4) conecta o Adobe Brand Visibility aos dados do GA4 de sua organização, para que você possa medir como a descoberta orientada por IA de plataformas como ChatGPT, Gemini, Copilot, Claude e Perplexity se traduz em engajamento real no site e em resultados de negócios. Após conectar uma propriedade do GA4, o Adobe Brand Visibility extrai as métricas de tráfego de referência, engajamento e conversão que o GA4 atribui a essas origens e as exibe no painel **Tráfego de referência** na guia **Impacto nos negócios**.

>[!IMPORTANT]
>
>A integração com o GA4 está incluída na oferta paga do Adobe Brand Visibility. Os clientes que usam a versão de avaliação gratuita não poderão conectar o GA4 até fazerem a atualização para uma oferta paga.

## Antes de começar {#before-you-begin}

Para concluir a conexão necessária:

* Uma conta do Google com pelo menos Acesso de **Visualizador** na propriedade do GA4 que você deseja conectar. O acesso no nível da propriedade é gerenciado no Google Analytics em **Administrador > Gerenciamento de acesso à propriedade**.
* Permissão para gerenciar a configuração no Adobe Brand Visibility (caso contrário, o botão Conectar ficará visível, mas desabilitado).
* Um navegador que permite pop-ups da origem do Adobe Brand Visibility; a etapa de logon do Google é aberta em uma nova guia.

Você **não** precisa criar um projeto do Google Cloud, gerar uma conta de serviço, fazer upload de uma chave JSON ou inserir uma ID de propriedade. O Adobe Brand Visibility faz a mediação da conexão por meio da tela padrão de consentimento do OAuth do Google.

## Conectar o GA4 ao painel Tráfego de referência {#connect}

O fluxo de conexão começa no painel [Tráfego de referência](/help/dashboards/referral-traffic.md) da seguinte maneira:

1. Abra o painel **Tráfego de referência** no Adobe Brand Visibility.

1. Abra a guia **Impacto nos negócios**.

   ![Tráfego de referência, guia Impacto nos negócios com o banner Conectar para ver o impacto nos negócios](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Selecione **Conectar ao Analytics**, que direcionará você automaticamente para **Gerenciamento de marcas > Analytics**. No seletor de provedores do Analytics, selecione **Conectar o Google Analytics 4**.

   ![Seletor de provedores do Analytics no Gerenciamento de marcas, com Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Selecione **Conectar conta**. Uma nova guia do navegador é aberta na tela de logon do Google.

1. Faça logon com a conta do Google que tem acesso à propriedade do GA4 à qual desejar se conectar. Aprove a permissão `See and download your Google Analytics data` (escopo `analytics.readonly`) quando o Google solicitar.

1. O Google redireciona você para o Adobe Brand Visibility, que lista as propriedades do GA4 às quais sua conta tem acesso. Selecione a propriedade a ser conectada e envie.

1. Retorne à guia Adobe Brand Visibility. A guia do Analytics detecta automaticamente a conexão concluída e o cartão do GA4 mostra o status **Conectado**.

### Depois que você se conectar {#after-connect}

Depois que o GA4 estiver conectado ao Adobe Brand Visibility, ocorre o seguinte:

* O Adobe Brand Visibility preenche retroativamente as **últimas quatro semanas completas do calendário** e a **semana atual do calendário até o momento**.
* Após o preenchimento retroativo, os dados são atualizados **diariamente** com um pull do **dia anterior completo**.

>[!NOTE]
>
>O preenchimento retroativo pode levar algumas horas para ser concluído. O painel Impacto nos negócios começa a se preencher progressivamente à medida que os dados chegam; nenhuma ação é necessária enquanto o preenchimento retroativo é executado.

Se você se reconectar (por exemplo, para alternar entre a conta do Google ou a propriedade do GA4), apenas a semana atual do calendário será preenchida novamente; as semanas anteriores que já foram carregadas serão preservadas.

## Como funciona {#how-it-works}

### Modelo de conexão

A integração utiliza o fluxo padrão OAuth 2.0 delegado pelo usuário do Google. O Adobe Brand Visibility armazena um token de atualização com escopo para a propriedade do GA4 selecionada e esse token permite que o Adobe Brand Visibility chame a API de dados do GA4 em seu nome (com acesso somente leitura) até que você a revogue da sua conta do Google.

### Como o tráfego de LLMs é identificado

O Adobe Brand Visibility solicita ao GA4 apenas as sessões que o próprio GA4 atribui a uma plataforma de LLM. Hoje, essas são sessões cujo `sessionSourceMedium` corresponde a um dos `chatgpt`, `gemini.google.com`, `copilot.microsoft.com`, `claude` ou `perplexity`. A lista de fontes de LLM compatíveis é mantida pela Adobe e pode se expandir ao longo do tempo.

### Dados ingeridos {#data-ingested}

Cada extração diária gera um relatório agregado contendo o seguinte:

**Dimensões**

| Dimensão do GA4 | O que isso representa |
| --- | --- |
| `date` | O dia em que a sessão ocorreu. |
| `landingPage` | A primeira página que o visitante viu em seu site. |
| `countryId` | O país do visitante, conforme determinado pela localização geográfica do IP do GA4. |
| `deviceCategory` | Móvel/desktop/tablet. |
| `sessionSourceMedium` | A origem/meio LLM atribuída pelo GA4. |

**Métrica**

| Métrica do GA4 | O que isso representa |
| --- | --- |
| `sessions` | Número de sessões no bloco. |
| `screenPageViews` | Exibições de página no bloco. |
| `bounceRate` | Fração de sessões com rejeição. |
| `totalPurchasers` | Compradores distintos (se o comércio eletrônico estiver configurado no GA4). |
| `transactions` | Contagem de transações (se o comércio eletrônico estiver configurado). |
| `purchaseRevenue` | Receita de compras (US$). |
| `totalRevenue` | Receita total (US$). |

### Como a Adobe Brand Visibility usa esses dados

O Adobe Brand Visibility usa esses dados para preencher o desempenho no nível da página, detalhamentos por origem, divisões por país e dispositivo e tendências ao longo do tempo no painel Impacto nos negócios. Nenhum dado é usado para treinar modelos ou compartilhado fora do locatário.

### O que não é ingerido

Nenhum identificador de usuário (ID de cliente do Google, endereço de IP, ID de dispositivo), nenhuma linha em nível de sessão, nenhuma linha em nível de evento, nenhuma dimensão ou métrica personalizada além das listadas acima e nenhuma definição de público-alvo ou segmento do GA4.

## Perguntas frequentes {#faq}

P: A integração com o GA4 está disponível durante a versão de avaliação?

Não. A integração está disponível apenas para clientes que usam a versão paga do Adobe Brand Visibility.

P: Preciso criar um projeto ou uma conta de serviço do Google Cloud?

Não. A conexão é um logon padrão do Google. O Adobe Brand Visibility gerencia o cliente OAuth do Google no lado da Adobe; você só precisa de uma conta do Google com acesso de visualizador na propriedade do GA4.

P: Quais dados são coletados ou armazenados?

O Adobe Brand Visibility funciona com métricas agregadas da API de dados do GA4 autorizada pela sua organização, e não com dados brutos no nível do evento.

P: Como os dados são ingeridos?

Sua organização autoriza o Adobe Brand Visibility a consultar a API de dados do GA4 para a propriedade selecionada. O tráfego de referência alinhado às origens de LLM é consumido por meio dessa API.

P: Com que frequência os dados são atualizados?

Os dados são atualizados **diariamente** (dia anterior completo após a conclusão do preenchimento retroativo).

P: Os dados brutos no nível do evento são armazenados no Adobe Brand Visibility?

Não. Somente as métricas **agregadas** são usadas para entender os padrões e as tendências de tráfego.

P: URLs completos, strings de consulta ou conteúdo da página são armazenados?

Os caminhos das páginas de destino são ingeridos como parte do relatório padrão; as strings de consulta e o conteúdo da página não são ingeridos para essa integração.

P: Os identificadores de usuário (ID do cliente do Google, endereço de IP, ID do dispositivo) são armazenados?

Não.

P: Por quanto tempo os dados ficam retidos?

Atualmente, os dados são armazenados por tempo indeterminado.

P: Os dados são criptografados quando estão em trânsito e inativos?

Atualmente, os dados são criptografados em trânsito, mas não em repouso. Isso pode mudar em atualizações futuras.

P: Os dados históricos são preenchidos retroativamente?

Sim. Após uma configuração bem-sucedida, as últimas quatro semanas completas do calendário e a semana atual são preenchidas retroativamente. Veja também [Depois que você se conecta](#after-connect).

P: Posso desconectar ou revogar o acesso?

Sim, a qualquer momento. Você pode reconectar uma conta ou propriedade diferente no cartão do GA4 no Adobe Brand Visibility ou revogar completamente o acesso do Adobe Brand Visibility na sua conta do Google em [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions). A revogação do acesso impede novas coletas de dados; os dados agregados ingeridos anteriormente permanecem no Adobe Brand Visibility.

P: Minha propriedade do GA4 está conectada, mas o Impacto nos negócios está vazio. Por quê?

OAdobe Brand Visibility só extrai sessões que o próprio GA4 atribui a uma origem/meio de LLM compatível (hoje: ChatGPT, Gemini, Copilot, Claude, Perplexity). Se sua propriedade do GA4 ainda não tiver registrado sessões de referência de qualquer uma dessas fontes na janela de tempo mostrada, o painel estará vazio, mesmo que a conexão esteja íntegra.
