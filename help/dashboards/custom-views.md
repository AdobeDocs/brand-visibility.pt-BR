---
title: Visualizações personalizadas
description: Saiba como usar Exibições personalizadas no Adobe Brand Visibility para criar painéis personalizados com as métricas, visualizações e filtros que são importantes para sua marca.
source-git-commit: a5dc58108ea63070d65876a4e3499c673ac0e69a
workflow-type: tm+mt
source-wordcount: '1330'
ht-degree: 6%
---

# Visualizações personalizadas {#custom-views}

As Exibições personalizadas no Adobe Brand Visibility permitem criar painéis personalizados que reúnem as métricas e visualizações relevantes para sua marca. Você pode usar exibições pré-configuradas como ponto de partida ou criar suas próprias exibições selecionando métricas, tipos de visualização, dimensões e filtros.

Use Exibições Personalizadas para:

* Crie painéis personalizados para suas necessidades de relatórios e análises.
* Reúna métricas de diferentes áreas do Adobe Brand Visibility em uma única visualização.
* Personalize a forma como os dados de desempenho são visualizados.
* Aplique filtros para focalizar sua análise.
* Anote eventos significativos, como lançamentos de campanhas ou alterações de produtos em gráficos de séries de tempo.
* Salvar exibições usadas com frequência como favoritos.
* Importar e exportar visualizações.

## Como acessar Exibições personalizadas {#access}

1. Faça logon no Adobe Brand Visibility.
1. Navegue até **Exibições Personalizadas**.
1. Selecione a marca e o site que deseja analisar.

A página Exibições personalizadas fornece acesso às exibições pré-configuradas e criadas por você.

![Página Exibições Personalizadas mostrando as guias Todos e Favoritos, o campo Exibições de pesquisa e a lista de exibições pré-configuradas](/help/dashboards/assets/custom-views-list.png)

### Procurar exibições disponíveis {#browse}

Use as guias a seguir para navegar pelas exibições:

* **Tudo:** Exibe todas as exibições disponíveis.
* **Favoritos:** exibe os modos de exibição que você marcou como favoritos.

Use as **Exibições de pesquisa** para encontrar uma exibição específica.

A lista de exibições exibe as seguintes informações:

| Coluna | Descrição |
|---|---|
| Nome | O nome e a descrição da exibição. |
| Criado por | O usuário ou sistema que criou a visualização. |
| Modificado por | O usuário que modificou a visualização pela última vez. |
| Visibilidade | A configuração de visibilidade associada à exibição. |
| Última atualização | A data e a hora em que a visualização foi atualizada pela última vez. |

## Visualizações pré-configuradas {#preconfigured-views}

O Adobe Brand Visibility fornece um conjunto de exibições pré-configuradas para ajudar você a começar sem criar um painel do zero.

| Exibir | Descrição |
|---|---|
| Visão geral | Fornece uma visão consolidada de visibilidade da marca, tráfego agêntrico, tráfego de referência, sentimento e desempenho competitivo. |
| Presença da marca | Explore onde, com que frequência e em quais tópicos sua marca é mencionada nas respostas geradas por IA. |
| Tráfego agêntico | Monitore as interações do agente de IA e os padrões de tráfego automatizados. |
| Tráfego de referência | Analise fontes de tráfego de referência, padrões de referência e métricas de conversão. |
| Oportunidades | Analisar as oportunidades existentes, os problemas identificados e os números do tráfego projetado. |
| Análise de sentimentos | Analise porcentagens de sentimento, mencione a distribuição, as tendências e as comparações de marca. |
| Desempenho do Concorrente | Compare participação de voz, visibilidade, posição e menções entre marcas. |

Selecione uma visualização pré-configurada para explorar suas métricas e visualizações. Você também pode duplicar uma visualização pré-configurada e personalizar a cópia para atender às suas necessidades de relatórios.

## Criar um modo de exibição personalizado {#create-view}

Você pode criar uma visualização personalizada do zero e adicionar widgets para criar seu painel.

Para criar uma exibição personalizada:

1. Navegue até **Exibições Personalizadas**.
1. Selecione **Criar exibição**.
1. Insira um nome para a exibição.
1. Insira uma descrição.
1. Selecione **Criar**.

![Criar caixa de diálogo de exibição com campos de Nome e Descrição](/help/dashboards/assets/custom-views-create-view.png)

A visualização recém-criada é aberta com um painel vazio. Selecione **Adicionar widget** para adicionar sua primeira visualização.

![Modo de exibição personalizado vazio com os botões de widget Exportar, Editar, Anotações e Adicionar](/help/dashboards/assets/custom-views-empty-view.png)

## Adicionar e configurar widgets {#widgets}

Os widgets são componentes individuais de uma exibição personalizada. Cada widget exibe dados com base nas métricas, no tipo de visualização, nas dimensões de agrupamento e nos filtros selecionados.

Para adicionar um widget:

1. Abra uma exibição personalizada.
1. Selecione **Adicionar widget**.
1. Insira um título de widget.
1. Selecione as métricas que deseja visualizar.
1. Selecione um tipo de visualização.
1. Defina configurações de visualização, dimensões de agrupamento e filtros adicionais, quando disponíveis.
1. Revise a pré-visualização.
1. Selecione **Salvar widget**.

![Criar uma nova caixa de diálogo de widget com o Seletor de métrica aberto](/help/dashboards/assets/custom-views-widget-metric-selector.png)

### Selecionar métricas {#select-metrics}

Use o seletor **Métrica** para procurar e selecionar as métricas que deseja incluir em um widget. As métricas são organizadas por categoria. Use a **Métrica de pesquisa** para encontrar uma métrica específica.

Por exemplo, as métricas de Presença da marca incluem:

* Participação de voz
* Brand Visibility
* Visibilidade da fonte
* Prompts que mencionam a marca
* Prompts que citam a marca
* Total de prompts

### Selecionar um tipo de visualização {#select-visualization}

Use o seletor de **Visualização** para escolher como as métricas selecionadas serão exibidas. Os tipos de visualização disponíveis incluem:

| Visualização | Descrição |
|---|---|
| KPI | Exibir valores de métricas principais. |
| Linha | Visualizar alterações nas métricas ao longo do tempo. |
| Barra vertical | Comparar valores usando barras verticais. |
| Barra horizontal | Comparar valores usando barras horizontais. |
| Rosquinha | Visualize a distribuição de valores. |
| Tabela | Exibir dados em formato tabular. |

Dependendo da visualização selecionada, opções de configuração adicionais podem estar disponíveis:

* **Tema de cores:** personalize as cores usadas na visualização.
* **Série de pilhas:** Exiba séries de dados como barras empilhadas em visualizações com suporte.

### Dados do grupo {#group-data}

Use o seletor **Agrupar por** para analisar as métricas selecionadas por dimensões disponíveis. As dimensões de agrupamento disponíveis dependem da métrica selecionada.

Por exemplo, ao visualizar o Participação de voz, você pode agrupar os dados por Concorrente para comparar o participação de voz entre marcas concorrentes.

### Aplicar filtros de widget {#widget-filters}

Selecione **Adicionar filtro** no construtor de widget para refinar os dados exibidos no widget.

Os filtros disponíveis dependem das métricas e da configuração do widget selecionadas.

## Filtrar uma exibição personalizada {#filter-view}

Use os filtros na parte superior de uma exibição personalizada para refinar sua análise.

| Filtro | Descrição |
|---|---|
| Marca | Selecione a marca que deseja analisar. |
| Site | Selecione o site que deseja analisar. |
| Plataforma | Selecione a plataforma AI. |
| Intervalo de datas | Selecione o período do relatório. |

Selecione **Adicionar filtro** para aplicar filtros adicionais suportados pelos widgets do modo de exibição.

>[!NOTE]
>
>A disponibilidade de filtros adicionais depende dos widgets em tempo real incluídos na visualização. Se nenhum dos widgets atuais suportar filtros adicionais, a opção Adicionar filtro não estará disponível.

## Adicionar anotações {#annotations}

As anotações permitem marcar datas significativas nos gráficos de série temporal em uma exibição personalizada. Por exemplo, você pode adicionar anotações para lançamentos de campanha ou alterações de produto para analisar as tendências de desempenho junto com esses eventos.

Para adicionar uma anotação:

1. Abra uma exibição personalizada.
1. Selecione **Anotações**.
1. Selecione a data do evento.
1. Insira um rótulo.
1. Opcionalmente, informe uma descrição.
1. Em **Aplica-se a**, selecione uma das seguintes opções:
   * **Todas as marcas:** aplique a anotação a todas as marcas.
   * **Marcas específicas:** aplique a anotação às marcas selecionadas.
1. Selecione **Adicionar**.
1. Selecione **Concluído**.

As anotações fornecem contexto adicional ao interpretar alterações em gráficos de séries temporais.

## Gerenciar exibições personalizadas {#manage}

Na lista Exibições personalizadas, selecione as reticências (...) ao lado de uma visualização para acessar suas ações disponíveis.

| Ação | Descrição |
|---|---|
| Exibir | Abra a exibição para explorar suas métricas e visualizações. |
| Editar | Modifique a exibição. |
| Duplicado | Crie uma cópia da exibição. |
| Exportar | Exporte a view. |
| Excluir | Excluir a exibição, onde houver suporte. |

>[!NOTE]
>
>As ações disponíveis podem variar dependendo da exibição. Não é possível excluir exibições criadas pelo sistema.

### Editar um modo de exibição personalizado {#edit}

Abra um modo de exibição personalizado e selecione **Editar modo de exibição** para modificar o modo de exibição. Você também pode acessar a ação Editar na lista Exibições personalizadas.

### Duplicar uma visualização {#duplicate}

Para criar uma cópia de uma view existente:

1. Navegue até **Exibições Personalizadas**.
1. Localize a exibição que deseja duplicar.
1. Selecione as reticências (...) ao lado da exibição.
1. Selecione **Duplicar**.

Use a visualização duplicada como ponto de partida para seu próprio painel.

### Adicionar uma visualização aos favoritos {#favorites}

Selecione o ícone de estrela ao lado de uma exibição para marcá-lo como favorito. Você pode marcar uma exibição como favorita na lista Exibições personalizadas ou na exibição.

Para acessar seus modos de exibição favoritos, navegue até a guia **Favoritos**. Selecione o ícone de estrela novamente para remover uma exibição dos favoritos.

## Visualizações de importação e exportação {#import-export}

Exibições personalizadas suportam a importação e exportação de exibições.Para importar um modo de exibição, navegue até **Modos de Exibição Personalizados** e selecione **Importar**.

Para exportar uma view, use uma das seguintes opções:

* Selecione as reticências (...) ao lado de um modo de exibição na lista Modos de Exibição Personalizados e selecione **Exportar**.
* Abra uma exibição e selecione **Exportar**.

## Exibições personalizadas em ação {#in-action}

### Comparar a participação de voz entre concorrentes {#compare-share-of-voice}

Crie um widget para comparar o participação de voz entre marcas concorrentes.

Configure o widget da seguinte maneira:

| Configuração | Seleção |
|---|---|
| Título do widget | Participação de voz por Concorrente |
| Métrica | Participação de voz |
| Visualização | Barra vertical |
| Agrupar por | Concorrente |

Revise a visualização na seção Visualização e selecione **Salvar widget** para adicioná-lo ao seu modo de exibição personalizado.

![Criar uma nova caixa de diálogo de widget configurada para mostrar Participação de voz por Concorrente como um gráfico de barras vertical](/help/dashboards/assets/custom-views-widget-share-of-voice.png)

![Modo de exibição personalizado mostrando o widget Participação de voz por Concorrente](/help/dashboards/assets/custom-views-share-of-voice-widget-added.png)
