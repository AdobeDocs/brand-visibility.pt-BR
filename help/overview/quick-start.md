---
title: Início rápido
description: Saiba como integrar a marca e o domínio, ativar a versão de avaliação e concluir a configuração do Adobe Brand Visibility (antigo LLM Optimizer).
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# Início rápido

Para começar a usar o Adobe Brand Visibility, conclua o processo de integração. Em seguida, personalize categorias, tópicos e prompts, configure o encaminhamento de logs da CDN e abra os [painéis](/help/dashboards/dashboards-overview.md) para obter insights mais completos.

>[!NOTE]
>
>O LLM Optimizer evoluiu para o Adobe Brand Visibility, combinando os recursos de otimização da Adobe com a inteligência de mercado do Semrush em um único fluxo de trabalho. Agora, os clientes podem passar, de maneira integrada, da identificação de lacunas na visibilidade da IA à priorização de oportunidades e à implementação de otimizações que melhoram a visibilidade da marca.


## Experiência centrada na marca {#brand-centric-experience}

Por padrão, clientes começam com uma interface focada na marca e uma configuração orientada pela integração. Nesta interface, cada organização começa com uma marca ativa e outras marcas sugeridas à sua escolha. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Visão geral da integração

O processo de integração começa com a integração do seu domínio e do nome da sua marca. Cada parte da jornada de integração é detalhada abaixo, juntamente com dicas úteis sobre como começar a usar o Adobe Brand Visibility o mais rápido possível.

### Permitir que o Adobe Brand Visibility acesse páginas públicas

Para fornecer conteúdo preciso e recomendações técnicas, o Adobe Brand Visibility precisa de acesso às suas páginas direcionadas ao público. Isso é feito por meio de um rastreador interno seguro (agente de usuário Spacecat/1.0) e do serviço IA de conteúdo.

O serviço IA de conteúdo analisa o conteúdo disponível publicamente para criar uma base de conhecimento que viabiliza recursos como oportunidades de perguntas frequentes, verificação de fatos de declarações de marca e recomendações de conteúdo.

#### Requisitos de configuração

* Adicione o agente de usuário `Spacecat/1.0` ao incluo na lista de permissões no arquivo robots.txt do site ou nas regras de gerenciamento de tráfego de bot.
* Inclua na lista de permissões os endereços IP e os intervalos CIDR listados abaixo na sua configuração de gerenciamento de tráfego de bot, firewall ou CDN para permitir que os serviços da Adobe Brand Visibility acessem suas páginas direcionadas ao público.
* Verifique se as páginas direcionadas ao público não estão bloqueadas no nível do domínio ou CDN. O acesso restrito pode impedir que o Adobe Brand Visibility analise o conteúdo e gere insights e recomendações de otimização.

#### Endereços IP a serem incluídos na lista de permissões

Para garantir que o Adobe Brand Visibility possa acessar seu conteúdo voltado para o público, inclua na lista de permissões os seguintes endereços IP e intervalos CIDR:

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### Solução de problemas de acesso

Se a visibilidade do conteúdo parecer baixa no painel ou se as recomendações esperadas estiverem ausentes, verifique se o Adobe Brand Visibility tem acesso às suas páginas direcionadas ao público.O acesso restrito é uma causa comum de indexação incompleta e pode afetar recursos como oportunidades de perguntas frequentes, verificação de fatos de declarações de marca e recomendações de conteúdo.

Além disso, verifique se o agente de usuário `Spacecat/1.0` e os endereços IP listados acima são permitidos pelas configurações de controle de acesso aplicáveis do site.

## Etapa 1: integrar o nome da sua marca e o domínio {#step-1-onboard-your-domain}

Para começar a usar o Adobe Brand Visibility, primeiro ative sua versão de avaliação (se elegível) e integre o nome da sua marca e o domínio.

### Ativar sua versão de avaliação

O fluxo de ativação é diferente dependendo do produto Adobe.

#### Clientes do AEM Cloud

Para ativar sua versão de avaliação, como cliente do AEM Cloud, você pode:

* Navegue até [Experience Hub](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) e use o cartão Anúncio do produto para ativar o Adobe Brand Visibility. Após selecionar **Experimentar o Adobe Brand Visibility**, você será redirecionado(a) para [https://abv.adobe.com](https://abv.adobe.com). Faça logon por meio do IMS e insira um domínio e um nome de marca para iniciar o processo de integração.
* Ou vá diretamente para [https://abv.adobe.com](https://abv.adobe.com) e faça logon.

![Versão de avaliação do Adobe Brand Visibility](/help/overview/assets/llm-trial.png)

#### Adobe Analytics e Adobe Customer Journey Analytics

Para os clientes do Adobe Analytics e do Adobe Customer Journey Analytics, será exibido um banner na página inicial da Experience Cloud.

![Página inicial do Experience Cloud com o banner Iniciar versão de avaliação do Adobe Brand Visibility](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Você pode ativar sua versão de avaliação de uma das seguintes maneiras:

* Selecione **Iniciar versão de avaliação do Adobe Brand Visibility** no banner.
* Ou vá diretamente para [https://abv.adobe.com](https://abv.adobe.com) e faça logon.

Depois que a versão de avaliação estiver ativa, continue com a integração do nome da sua marca e do domínio.

>[!NOTE]
>
> * **Versão de avaliação gratuita:** os clientes da AEM Cloud e do Adobe Analytics/Customer Journey Analytics podem utilizar a versão de avaliação gratuita do Adobe Brand Visibility.
> * **Os clientes que ativarem a versão de avaliação a partir do dia 1º de abril de 2026** poderão usar até 100 prompts, um domínio e implantar otimizações em até 50 URLs para um único tipo de oportunidade.
> * **Os clientes que ativaram a versão de avaliação antes de 1º de abril de 2026** continuam tendo acesso a até 200 prompts, de acordo com seus termos existentes.
>
>O uso além dos limites incluídos requer um contrato de licença separado. O acesso é fornecido no “estado em que se encontra” e “conforme disponível” e pode ser modificado, limitado ou removido a qualquer momento. Entre em contato com o seu representante de conta para obter mais informações.

#### Integrar o nome da sua marca e o domínio

Integre o nome e o domínio da sua marca para começar a usar o Adobe Brand Visibility.

1. Insira o nome da sua marca e o domínio associado.

   * Esse deve ser o domínio principal em que você deseja analisar e otimizar o conteúdo.

1. Integração concluída.

   * Depois de enviado, o Adobe Brand Visibility começa a analisar seu domínio e gerar insights.

>[!NOTE]
>Os prompts adicionados recentemente não aparecerão na [exibição Visibilidade da marca](/help/dashboards/brand-visibility-overview.md) até que o processamento seja concluído.

>[!NOTE]
>O domínio fornecido será usado por todos da sua organização e não poderá ser alterado.

Um pequeno conjunto de categorias, tópicos e prompts é gerado durante a fase de integração. A análise de presença da marca nesses prompts estará disponível logo após a integração do site.

A capacidade de implantar otimizações na borda também está disponível. Saiba mais em [Otimizar na borda — Perguntas frequentes](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

Além disso, configure o [encaminhamento de logs da CDN](#step-4) para análise do tráfego. O Adobe Brand Visibility exige dados de Presença da marca e insights do tráfego agêntico e de referência para identificar oportunidades e fornecer recomendações prescritivas que aumentam a visibilidade da IA.

### Clientes que não usam a AEM Cloud

Depois que sua organização finalizar o contrato comercial, você será integrado ao Adobe Brand Visibility com o domínio selecionado por sua organização. Quando a integração terminar, faça logon em [https://abv.adobe.com](https://abv.adobe.com).

## Etapa 2: personalizar categorias, tópicos e prompts {#step-2-customize-categories-topics-and-prompts}

Após a integração do site, você poderá visualizar a análise de presença da marca com base no pequeno conjunto de prompts gerados automaticamente durante a fase de integração. Daqui para frente, você pode personalizar categorias, tópicos e prompts para a sua marca.

### Categorias, tópicos e prompts da experiência centrada na marca

Você pode adicionar categorias, tópicos e prompts da seguinte maneira:

* **Categorias** - Navegue até **Gerenciamento de marcas** e clique em **Categorias**. As categorias são definidas em nível global e se aplicam a todas as marcas no Gerenciamento de marcas.

  ![Gerenciamento de marcas com Categorias na navegação](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Tópicos e prompts** — Navegue até **Gerenciamento de prompts** para criar tópicos e prompts, incluindo prompts para uma marca específica.

>[!NOTE]
>Os prompts exatos que você solicita aos LLMs não estão disponíveis publicamente, pois não são divulgados pelos LLMs.

>[!NOTE]
>
> Para obter mais detalhes sobre como configurar categorias, tópicos e prompts, consulte a página [Práticas recomendadas para configurar categorias, tópicos e prompts](/help/overview/best-practices-topics-prompts.md).

## Etapa 3: insights de presença da marca

Após a integração do domínio, você verá informações iniciais na visualização Presença da marca, com base nos prompts gerados automaticamente durante a integração. Depois de personalizar suas próprias categorias, tópicos e prompts, o Adobe Brand Visibility acionará automaticamente a análise da Presença da marca nos prompts fornecidos e os resultados estarão disponíveis em 24 horas.

Acesse **Presença da marca** e selecione a marca cuja Presença da marca deseja visualizar, utilizando o menu suspenso de marcas. Você também pode exibir a visibilidade da marca em um nível de **Todas as marcas** com essa experiência.

## Etapa 4: fornecer informações para encaminhamento de logs da CDN {#step-4}

Para ter acesso às análises de tráfego agêntico e tráfego de referência, registre o encaminhamento de logs da CDN para que o Adobe Brand Visibility possa ler seus logs de acesso.

### Encaminhamento de logs da CDN

Você pode adicionar informações de encaminhamento de logs da CDN a partir de **Gerenciamento de marcas** da seguinte maneira: abra **Gerenciamento de marcas** e clique no rótulo **CDN**.

![Gerenciamento de marcas: encaminhamento de logs da CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Para obter detalhes sobre o encaminhamento de logs ao usar uma CDN gerenciada pelo cliente (BYOCDN), consulte [Visão geral do encaminhamento de logs BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md)


## Etapa 5: explorar painéis e agir

Depois de fornecer as informações para o encaminhamento de logs da CDN, você poderá acessar o painel desejado na seção de navegação à esquerda.

* Acesse a [exibição da Visibilidade da marca](/help/dashboards/brand-visibility-overview.md) para conferir sua pontuação de visibilidade e acompanhar seu desempenho em relação a outras marcas.
* Explore os painéis de tráfego [agêntico](/help/dashboards/agentic-traffic.md) e [de referência](/help/dashboards/referral-traffic.md), caso o encaminhamento de logs da CDN tenha sido configurado.
* Usar [oportunidades](/help/dashboards/opportunities-overview.md) para identificar melhorias técnicas e de conteúdo.
* Exportar dados e colaborar com sua equipe ou convidar um colega de trabalho para usar o produto.

Por fim, para compreender plenamente os recursos do Adobe Brand Visibility, você deve explorar todos os [painéis](/help/dashboards/dashboards-overview.md) disponíveis.

