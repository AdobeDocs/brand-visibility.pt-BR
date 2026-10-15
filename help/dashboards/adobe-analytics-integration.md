---
title: Integração do Adobe Analytics
description: Saiba como conectar o Adobe Analytics ao Adobe Brand Visibility para medir a descoberta orientada por IA, o engajamento de sites e os resultados comerciais no painel Tráfego de referência.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 100%
---

# Integração do Adobe Analytics

A integração do Adobe Analytics conecta o Adobe Brand Visibility aos dados do Adobe Analytics de sua organização para que você possa medir como a descoberta orientada por IA se traduz em engajamento real do site e resultados comerciais. Após a conclusão do processo de integração, os dados estarão disponíveis no painel **Tráfego de referência**, na guia **Impacto nos negócios**.

Ao vincular dados de análise com insights de visibilidade de IA, o Adobe Brand Visibility ajuda a monitorar:

* Engajamento do usuário em páginas referenciadas por IA.
* Sinais de conversão vinculados a jornadas de descoberta de IA.
* Impacto no desempenho de otimizações GEO.

Essa integração preenche a lacuna entre a medição de visibilidade da IA e a análise de desempenho empresarial. As equipes agora podem ver não apenas onde a marca aparece nas respostas da IA, mas o que acontece depois que os usuários chegam.

## Disponibilidade {#availability}

>[!IMPORTANT]
>
>A integração do Adobe Analytics está incluída na oferta paga do Adobe Brand Visibility. Os clientes que usam a versão de avaliação gratuita não poderão conectar o Adobe Analytics até fazerem a atualização para uma oferta paga.

## Conectar o Adobe Analytics ao painel Tráfego de referência {#connect}

O fluxo de conexão começa no painel [Tráfego de referência](/help/dashboards/referral-traffic.md) da seguinte maneira:

### Antes de começar {#before-you-start}

* A integração do Adobe Analytics exige a oferta paga do Adobe Brand Visibility.
* Faça logon com uma conta da Adobe que tenha acesso ao Adobe Analytics na mesma organização IMS do site que você está configurando.
* O acesso ao produto Adobe Analytics deve incluir o conjunto de relatórios que você deseja conectar.
* Você deve ter permissão para gerenciar a configuração no Adobe Brand Visibility.

Não é necessário criar um projeto do Adobe Developer Console ou fornecer uma conta técnica, ID do cliente ou Segredo do cliente. O Adobe Brand Visibility usa seu logon existente da Adobe para descobrir as empresas da Adobe Analytics e os conjuntos de relatórios aos quais você já tem acesso.

1. Abra o painel [Tráfego de referência](/help/dashboards/referral-traffic.md). A visualização padrão é **Insights de tráfego**.

1. Selecione a guia **Impacto nos negócios**. Se nenhum provedor de análise estiver conectado, um banner será exibido: **Conecte-se para ver o impacto nos negócios**, com **Conecte-se ao Analytics**.

   ![Tráfego de referência, guia Impacto nos negócios com o banner Conectar para ver o impacto nos negócios](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Selecione **Conectar ao Analytics**, que direcionará você automaticamente para **Gerenciamento de marcas > Analytics**. No seletor de provedores do Analytics, selecione **Conectar o Adobe Analytics**.

   ![Seletor de provedores do Analytics no Gerenciamento de marcas, com Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Selecione **Conectar ao Adobe Analytics**. Se solicitado, faça logon com a conta da Adobe que tem acesso à organização IMS do site e aos conjuntos de relatórios do Adobe Analytics.

   ![Etapa de conexão do Adobe Analytics com o botão ](/help/dashboards/assets/brands-management-analytics-connect.png)Conectar ao Adobe Analytics

1. Se mais de uma empresa da Adobe Analytics estiver disponível por meio da sua conta, selecione a empresa proprietária do conjunto de relatórios necessário e, em seguida, selecione **Continuar**. Se apenas uma empresa qualificada estiver disponível, o Adobe Brand Visibility ignora esta etapa.

   ![Seletor de empresa do Adobe Analytics mostrando as empresas disponíveis](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. Revise as sugestões para **Conjunto de relatórios** e **Dimensão URL da página** e selecione **Salvar e habilitar**. Observe o seguinte:

   * O Adobe Brand Visibility pré-seleciona valores recomendados quando possível; é possível alterar qualquer seleção.
   * A dimensão padrão **Página** está disponível como o padrão.
   * Se você escolher um conjunto de relatórios diferente, o Adobe Brand Visibility carregará as opções de dimensão de página disponíveis desse conjunto.

   ![Tela de revisão do Conjunto de relatórios e da Dimensão URL da página com Salvar e habilitar](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. Depois de salvar, a configuração mostra o status **Conectado**. É possível retornar ao painel Tráfego de referência com **Ir para o painel Tráfego de referência**. Em **Tráfego de referência** na guia **Impacto nos negócios**, o status deve aparecer como **Conectado ao Adobe Analytics**.

   ![Configuração do Adobe Analytics mostrando o status Conectado, o conjunto de relatórios e a dimensão URL da página](/help/dashboards/assets/brands-management-analytics-connected.png)

### Se sua empresa ou conjunto de relatórios estiver ausente {#troubleshooting}

O fluxo de conexão reflete o acesso existente do usuário conectado ao Adobe Analytics; ele não concede acesso adicional.

* Confirme se você fez logon com a conta da Adobe e a organização IMS corretas.
* Peça a um administrador de produto ou administrador de sistema do Adobe Analytics que verifique a atribuição do produto, as permissões de perfil de produto e o acesso ao conjunto de relatórios.
* Após as alterações de acesso, faça logout e, se necessário, faça login novamente; em seguida, selecione **Conectar com o Adobe Analytics** mais uma vez.

### Depois que você se conectar {#after-connect}

* O Adobe Brand Visibility preenche retroativamente as **últimas quatro semanas completas do calendário** e a **semana do calendário atual até o momento**.
* Após o preenchimento retroativo, os dados são atualizados **diariamente** com um pull do **dia anterior completo**.

>[!NOTE]
>
>O preenchimento retroativo pode levar algumas horas para ser concluído.

## Ver o impacto nos negócios em ação

A visibilidade da IA é apenas parte da história. Para entender se seus esforços de otimização estão gerando resultados de negócios, você precisa saber o que acontece depois que os visitantes chegam ao site.

Este vídeo apresenta a exibição **Impacto nos negócios**, que combina o Adobe Brand Visibility com o Adobe Analytics para mostrar como o tráfego proveniente de referências de IA se transforma em engajamento, conversões e receita, ajudando você a medir o verdadeiro valor da sua presença na IA.

>[!VIDEO](https://video.tv.adobe.com/v/3492509/?captions=por_br&learn=on){transcript=true}

## Como funciona {#how-it-works}

### Configuração

Durante a configuração, você define qual conjunto de relatórios e dimensão de página o Adobe Brand Visibility usa na ingestão do Adobe Analytics. A dimensão de página pode ser o mapeamento `variables/page` padrão ou um `eVar` personalizado, dependendo do conjunto de relatórios.

### Como o tráfego de LLMs é identificado

O tráfego originado por LLM é identificado usando [Tipo de referenciador — Ferramentas de IA para conversas](https://experienceleague.adobe.com/pt-br/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools) do Adobe Analytics.

### Dados ingeridos {#data-ingested}

Os dados a seguir são ingeridos pelo Adobe Brand Visibility:

**Dimensões**

* Domínio do referenciador
* Tipo de referenciador
* País
* Tipo de dispositivo
* Dimensão da página selecionada

**Métrica**

* Visualizações da página
* Visitas
* Visitantes
* Entradas
* Saídas
* Rejeições
* Visitas de página única
* Tempo gasto
* Carrinhos
* Adições ao carrinho
* Remoções de itens do carrinho
* Visualizações do carrinho
* Check-outs
* Pedidos
* Receita
* Unidades

### Como a Adobe Brand Visibility usa esses dados

Este conjunto de dados fornece insights do Adobe Brand Visibility para:

* Desempenho do tráfego LLM em nível de página.
* Desempenho do referenciador em fontes de LLM.
* Tendências regionais e no nível do dispositivo.
* Resultados do comércio downstream.

## Perguntas frequentes {#faq}

P: A integração com o Adobe Analytics está disponível durante a versão de avaliação?

Não. A integração está disponível apenas para clientes que usam a versão paga do Adobe Brand Visibility.

P: Quais dados são coletados ou armazenados?

Consulte o capítulo [Dados ingeridos](#data-ingested) acima. O Adobe Brand Visibility funciona com métricas agregadas das APIs do Adobe Analytics autorizadas pela sua organização, e não com os dados brutos de cada ocorrência.

P: Como os dados são ingeridos?

Sua organização autoriza o Adobe Brand Visibility a consultar as APIs do Adobe Analytics. O tráfego de referência alinhado às fontes do LLM é consumido por meio dessas APIs.

P: Com que frequência os dados são atualizados?

Os dados são atualizados **diariamente** (dia anterior completo após a conclusão do preenchimento retroativo).

P: Os dados brutos no nível de ocorrência são armazenados no Adobe Brand Visibility?

Não. Somente as métricas **agregadas** são usadas para entender os padrões e as tendências de tráfego.

P: URLs completos, strings de consulta ou conteúdo da página são armazenados?

É possível ingerir URLs completos usados para a dimensão de página selecionada. As strings de consulta e o conteúdo da página não são ingeridos para esta integração.

P: Os identificadores de usuário (ECID, endereço IP, IDs de cookies) são armazenados?

Não.

P: Por quanto tempo os dados ficam retidos?

Tenha em mente que as políticas de retenção podem evoluir. Atualmente, os dados são armazenados por tempo indeterminado.

P: Os dados são criptografados quando estão em trânsito e inativos?

Atualmente, os dados são criptografados quando estão em trânsito, não inativos. Isso pode mudar em atualizações futuras.

P: Os dados históricos são preenchidos retroativamente?

Sim. Após uma configuração bem-sucedida, as últimas quatro semanas completas do calendário e a semana atual são preenchidas retroativamente. Veja também [Depois que você se conecta](#after-connect).
