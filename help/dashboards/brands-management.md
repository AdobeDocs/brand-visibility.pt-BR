---
title: Gerenciamento de marcas
description: Saiba como usar o Gerenciamento de marcas para criar marcas, configurar mercados, gerenciar URLs e conexões e organizar prompts.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# Gerenciamento de marcas

O Gerenciamento de marcas é o local central para configurar e gerenciar as marcas que você monitora no Adobe Brand Visibility. Aqui, você pode criar marcas, configurar os mercados onde sua marca é monitorada, gerenciar sites e aliases, organizar prompts e rastrear outras marcas em seu mercado.

Cada Presença da marca, estratégia de solicitação, biblioteca de solicitações e oportunidade no Adobe Brand Visibility está associada a uma marca.

![Lista de páginas de gerenciamento de marcas ativas e pendentes](/help/dashboards/assets/brands-management-overview.png)

## Criar uma marca {#create-a-brand}

Uma marca representa a empresa, o produto ou a organização que você deseja monitorar nas respostas geradas pela IA.

Durante a experiência de avaliação, você criará uma única marca como parte da integração. As edições aprimoradas suportam a criação e o gerenciamento de várias marcas no Gerenciamento de marcas.

Para criar uma marca:

1. Navegue até **Configuração** > **Gerenciamento de Marcas**.
1. Selecione **Criar Marca**.
1. Insira o nome da marca.
1. Opcionalmente, forneça uma descrição.
1. Selecione o setor.
1. Associar a marca a um site.
1. Selecione **Criar**.

Você também pode salvar uma marca como **Pendente** antes de ativá-la, se ela exigir revisão adicional.

![Adicionar um assistente de marca mostrando a etapa Noções básicas com nome de marca, descrição e setor](/help/dashboards/assets/brands-management-create-brand.png)

## Configurar mercados {#configure-markets}

Os mercados definem onde a Adobe Brand Visibility avalia sua Presença da marca.

Cada mercado inclui:

* País ou região
* Idioma
* Site

Você pode configurar vários mercados para cada marca para monitorar como sua marca aparece em diferentes regiões e idiomas.

As edições aprimoradas também permitem adicionar, opcionalmente, um conjunto inicial de prompts viabilizados pelo Semrush ao criar um mercado.

![Adicionar diálogo de mercado com país, idioma, site de mercado e uma opção para adicionar prompts sugeridos viabilizados pela Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gerenciar URLs de marca {#manage-brand-urls}

Use a guia **URLs** para gerenciar os sites associados à sua marca.

Os URLs da marca determinam quais sites a Adobe Brand Visibility associa à sua marca ao monitorar a Presença da marca e gerar insights.

Cada URL tem um dos seguintes estados:

| Status | Descrição |
|---|---|
| **Integrado** | O domínio foi registrado com o Adobe Brand Visibility. O Adobe Brand Visibility pode analisar o conteúdo do site, gerar oportunidades de otimização no site e conectar recursos baseados em CDN, como Tráfego e Tráfego de referência de agente. |
| **Site não registrado** | O URL está associado à marca somente para rastreamento de citação. A Adobe Brand Visibility não analisa o conteúdo do site nem gera oportunidades no site até que o domínio seja integrado. |

### Adicionar um URL {#add-a-url}

Adicione um URL para associar um site adicional à sua marca.

A adição de um URL permite que o Adobe Brand Visibility reconheça citações e menções desse site como parte da Presença da marca. No entanto, adicionar apenas uma URL **não** integra o domínio para análise de conteúdo.

Por exemplo:

* Sites regionais
* Sites de produtos
* Microsites
* Perfis de redes sociais
* Fontes de conteúdo obtidas

### Integrar um domínio {#onboard-a-domain}

A integração de um domínio o registra no Adobe Brand Visibility para análise e otimização de conteúdo.

Quando um domínio é integrado, o Adobe Brand Visibility pode:

* Rastree e analise o conteúdo do seu site.
* Gerar oportunidades de otimização no local.
* Conectar encaminhamento de log CDN.
* Insights do tráfego e do Tráfego de referência dos agentes de superfície.
* Meça o impacto das otimizações implantadas.

Durante a **avaliação**, você integra **um domínio** como parte do processo de ativação e integração da avaliação. Este domínio se torna o site principal usado para análise de conteúdo durante toda a avaliação.

Na **experiência aprimorada**, você pode integrar domínios adicionais na guia **URLs**. Se uma URL mostrar **Site não registrado**, será necessário integrar o domínio para desbloquear os recursos de análise e otimização no site.

>[!NOTE]
>
>Um URL pode ser associado a uma marca sem ser integrado. Nesse estado, o Adobe Brand Visibility usa o URL para rastreamento de citação, mas a análise no site, as oportunidades de otimização e os recursos baseados em CDN não estarão disponíveis até que o domínio seja integrado.

## Gerenciar conexões {#manage-connections}

Depois que um domínio for integrado, você poderá configurar conexões adicionais para esse URL.

Para gerenciar conexões:

1. Navegue até **Configuração** > **Gerenciamento de Marcas**.
1. Selecione uma marca.
1. Abra a guia **URLs**.
1. Selecione um URL integrado.
1. Clique em **Gerenciar conexões**.

As conexões disponíveis dependem do URL selecionado.

![Linha de URL integrada com o botão Gerenciar conexões realçado](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Caixa de diálogo Gerenciar conexões com as guias Configuração CDN, Console de Pesquisa do Google e Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuração da CDN {#cdn-configuration}

Configure sua CDN para habilitar a análise de site e os recursos de tráfego de IA.

Na guia Configuração de CDN, é possível:

* Verifique se o Adobe Brand Visibility pode acessar suas páginas públicas.
* Configure o encaminhamento de log CDN para habilitar tráfego de agente e insights de Tráfego de referência.
* Configure o roteamento para suportar implantações de otimização baseadas em borda. Consulte [Otimizar na Edge](/help/dashboards/optimize-at-edge/overview.md) para obter mais detalhes.

O status da conexão e o andamento da configuração são exibidos para cada recurso. Para obter mais detalhes, consulte [Encaminhamento de Log BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Conecte o Google Search Console para enriquecer o Adobe Brand Visibility com dados de desempenho de pesquisa.

Depois de conectar sua conta, a Adobe Brand Visibility pode usar as métricas do Console de pesquisa da Google para fornecer contexto adicional para oportunidades de otimização e desempenho de pesquisa. Para obter mais detalhes, consulte [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Análise {#analytics}

Conecte seu provedor de análises para medir o impacto comercial do tráfego orientado por IA.

Os provedores compatíveis incluem:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

As integrações do Analytics permitem a criação de relatórios sobre tráfego de referência, engajamento, conversões e receita atribuída ao tráfego gerado pela IA.

## Gerenciar aliases {#manage-aliases}

Os alias representam nomes alternativos para sua marca que podem aparecer nas respostas geradas pela IA.

Por exemplo, você pode configurar abreviações, nomes de produtos ou variações de marca comumente usadas como aliases. As menções desses aliases são atribuídas à marca principal ao calcular a Presença da marca.

![A guia Aliases da Marca não mostra aliases configurados](/help/dashboards/assets/brands-management-aliases.png)

## Gerenciar Categorias {#manage-categories}

As categorias organizam prompts para uma marca em seus mercados. Elas fornecem uma maneira consistente de organizar, filtrar e relatar prompts relacionados, independentemente do mercado em que são rastreados.

Cada categoria contém uma coleção de prompts agrupados por um tema comum.

* Na **experiência de avaliação**, os prompts são organizados em **Tópicos**.
* Na **experiência aprimorada**, os **Tópicos** foram renomeados para **Subcategorias**, fornecendo uma estrutura organizacional mais flexível e mantendo o mesmo relacionamento com as Categorias.

Use a guia **Categorias** para:

* Criar e gerenciar categorias.
* Crie e gerencie tópicos (avaliação) ou subcategorias (aprimorado).
* Visualize o número de prompts atribuídos a cada categoria.
* Exibir os mercados onde os prompts na categoria são rastreados.

### Criar uma categoria {#create-a-category}

Para criar uma categoria:

1. Navegue até **Configuração** > **Gerenciamento de Marcas**.
1. Selecione a marca que deseja gerenciar.
1. Abra a guia **Categorias**.
1. Selecione **Adicionar Categoria**.
1. Insira um nome de categoria.
1. Salve as alterações.

>[!NOTE]
>
>As categorias estão disponíveis nas experiências de avaliação e aprimorada. Na experiência aprimorada, **Tópicos** foram renomeados para **Subcategorias**. Os tópicos existentes são preservados e aparecem como subcategorias em sua categoria correspondente após a atualização.

![Gerencie a guia Categorias com uma lista de categorias, contagens de prompts e mercados](/help/dashboards/assets/brands-management-categories.png)

## Rastrear outras marcas {#track-other-brands}

É possível configurar marcas adicionais para fornecer contexto à sua Presença da marca.

Para cada marca rastreada, especifique:

* Nome da marca
* Site

O rastreamento de outras marcas permite que o Presença da marca compare seu desempenho com outras marcas no mesmo mercado.

![Guia de rastreamento de outras marcas com opções para carregar um CSV ou adicionar outra marca](/help/dashboards/assets/brands-management-track-other-brands.png)
