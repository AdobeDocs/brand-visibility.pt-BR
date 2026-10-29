---
title: Gerenciamento de marcas
description: Saiba como usar o Gerenciamento de marcas para criar marcas, configurar mercados, gerenciar URLs e conexões e organizar prompts.
source-git-commit: ec33d042e340f9fceaaf10721fce2681b4fe09a5
workflow-type: tm+mt
source-wordcount: '2907'
ht-degree: 39%
---

# Gerenciamento de marcas

O Gerenciamento de marcas é o local central para configurar e gerenciar as marcas que você monitora no Adobe Brand Visibility. Aqui é possível criar marcas, configurar os mercados onde sua marca é monitorada, gerenciar sites e aliases, organizar prompts e monitorar outras marcas em seu mercado.

Cada painel de Presença da marca, Estratégia de prompts, Biblioteca de prompts e Oportunidade no Adobe Brand Visibility está associado a uma marca.

![Página do Gerenciamento de marcas que lista marcas ativas e pendentes](/help/dashboards/assets/brands-management-overview.png)

## Criar uma marca {#create-a-brand}

Uma marca representa a empresa, o produto ou a organização que você deseja monitorar nas respostas geradas por IA.

Durante a experiência de avaliação, você criará uma única marca como parte da integração. As edições aprimoradas permitem criar e gerenciar várias marcas no Gerenciamento de marcas.

Para criar uma marca:

1. Navegue até **Configuração** > **Gerenciamento de Marcas**.
1. Selecione **Criar marca**.
1. Insira o nome da marca.
1. Opcionalmente, forneça uma descrição.
1. Selecione o setor.
1. Associe a marca a um site.
1. Selecione **Criar**.

Você também pode salvar uma marca como **Pendente** antes de ativá-la, se ela exigir revisão adicional.

![Assistente de adição de marca mostrando a etapa Ações básicas com as opções de nome de marca, descrição e setor](/help/dashboards/assets/brands-management-create-brand.png)

## Configurar mercados {#configure-markets}

Os mercados definem onde a Adobe Brand Visibility avalia sua Presença da marca.

Cada mercado inclui:

* País ou região
* Idioma
* Site

Você pode configurar vários mercados para cada marca para monitorar como sua marca aparece em diferentes regiões e idiomas.

As edições aprimoradas também permitem adicionar, opcionalmente, um conjunto inicial de prompts viabilizados pelo Semrush ao criar um mercado.

![Adicionar caixa de diálogo de mercado com país, idioma, site de mercado e uma opção para adicionar prompts sugeridos viabilizados pelo Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gerenciar URLs da marca {#manage-brand-urls}

Use a guia **URLs** para gerenciar os sites associados à sua marca.

Os URLs da marca determinam quais sites o Adobe Brand Visibility associa à sua marca ao monitorar a Presença da marca e gerar insights.

Cada URL tem um dos seguintes estados:

| Status | Descrição |
|---|---|
| **Integrado** | O domínio foi registrado com o Adobe Brand Visibility. O Adobe Brand Visibility pode analisar o conteúdo do site, gerar oportunidades de otimização no site e conectar recursos baseados na CDN, como Tráfego agêntico e Tráfego de referência. |
| **Site não registrado** | O URL está associado à marca somente para rastreamento de citação. O Adobe Brand Visibility não analisa o conteúdo do site nem gera oportunidades no site até que o domínio seja integrado. |

### Adicionar um URL {#add-a-url}

Adicione um URL para associar um site adicional à sua marca.

A adição de um URL permite que o Adobe Brand Visibility reconheça citações e menções desse site como parte da Presença da marca. No entanto, adicionar apenas um URL **não** integra o domínio para análise de conteúdo.

Por exemplo:

* Sites regionais
* Sites de produtos
* Microsites
* Perfis de redes sociais
* Origens de conteúdo conquistado

### Integrar um domínio {#onboard-a-domain}

A integração de um domínio o registra no Adobe Brand Visibility para análise e otimização de conteúdo.

Quando um domínio é integrado, o Adobe Brand Visibility pode:

* Rastrear e analisar o conteúdo do site.
* Gerar oportunidades de otimização no local.
* Conectar o encaminhamento de logs da CDN.
* Apresentar insights do tráfego agêntico e do tráfego de referência.
* Medir o impacto das otimizações implantadas.

Durante a **avaliação**, você integra **um domínio** como parte do processo de ativação e integração da avaliação. Este domínio se torna o site principal usado para análise de conteúdo durante toda a avaliação.

Na **experiência aprimorada**, você pode integrar domínios adicionais na guia **URLs**. Se uma URL mostrar **Site não registrado**, será necessário integrar o domínio para desbloquear os recursos de análise e otimização no site.

>[!NOTE]
>
>Um URL pode ser associado a uma marca sem ser integrado. Nesse estado, o Adobe Brand Visibility usa o URL para rastreamento de citação, mas a análise no site, as oportunidades de otimização e os recursos baseados em CDN não estarão disponíveis até que o domínio seja integrado.

## Gerenciar conexões {#manage-connections}

Depois que um domínio for integrado, você poderá configurar conexões adicionais para esse URL.

Para gerenciar conexões:

1. Navegue até **Configuração** > **Gerenciamento de marcas**.
1. Selecione uma marca.
1. Abra a guia **URLs**.
1. Selecione um URL integrado.
1. Clique em **Gerenciar conexões**.

As conexões disponíveis dependem do URL selecionado.

![Linha de URL integrado com o botão Gerenciar conexões realçado](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Caixa de diálogo Gerenciar conexões com as guias Configuração de CDN, Google Search Console e Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuração da CDN {#cdn-configuration}

Configure sua CDN para habilitar a análise de site e os recursos de tráfego de IA.

Na guia Configuração de CDN, é possível:

* Verificar se o Adobe Brand Visibility pode acessar suas páginas públicas.
* Configurar o encaminhamento de log CDN para habilitar insights de tráfego agêntico e tráfego de referência.
* Configurar o roteamento para oferecer suporte a implantações de otimização baseadas em borda. Consulte [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md) para obter mais detalhes.

O status da conexão e o andamento da configuração são exibidos para cada recurso. Para obter mais detalhes, consulte [Encaminhamento de log BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Conecte o Google Search Console para enriquecer o Adobe Brand Visibility com dados de desempenho de pesquisa.

Depois de conectar sua conta, a Adobe Brand Visibility pode usar as métricas do Google Search Console para fornecer contexto adicional para oportunidades de otimização e desempenho de pesquisa. Para obter mais detalhes, consulte [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Conecte seu provedor de análises para medir o impacto nos negócios do tráfego orientado por IA.

Os provedores compatíveis incluem:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

As integrações do Analytics permitem a criação de relatórios sobre tráfego de referência, engajamento, conversões e receita atribuída ao tráfego gerado por IA.

## Gerenciar aliases {#manage-aliases}

Os aliases representam nomes alternativos para a sua marca que podem aparecer em respostas geradas por IA.

Por exemplo, você pode configurar abreviações, nomes de produtos ou variações de marca comumente usadas como aliases. As menções desses aliases são atribuídas à marca principal ao calcular a Presença da marca.

![Guia Aliases da marca mostrando que não há aliases configurados](/help/dashboards/assets/brands-management-aliases.png)

## Gerenciar categorias {#manage-categories}

As categorias organizam prompts para uma marca em seus mercados. Elas fornecem uma maneira consistente de organizar, filtrar e relatar prompts relacionados, independentemente do mercado em que são rastreados.

Cada categoria contém uma coleção de prompts agrupados por um tema comum.

* Na **experiência de avaliação**, os prompts são organizados em **Tópicos**.
* Na **experiência aprimorada**, os **Tópicos** foram renomeados para **Subcategorias**, fornecendo uma estrutura organizacional mais flexível e mantendo o mesmo relacionamento com as Categorias.

Use a guia **Categorias** para:

* Criar e gerenciar categorias.
* Criar e gerenciar tópicos (avaliação) ou subcategorias (aprimorado).
* Visualizar o número de prompts atribuídos a cada categoria.
* Visualizar os mercados onde os prompts da categoria são rastreados.

### Criar uma categoria {#create-a-category}

Para criar uma categoria:

1. Navegue até **Configuração** > **Gerenciamento de marcas**.
1. Selecione a marca que deseja gerenciar.
1. Abra a guia **Categorias**.
1. Selecione **Adicionar categoria**.
1. Insira um nome de categoria.
1. Salve as alterações.

>[!NOTE]
>
>As categorias estão disponíveis nas experiências de avaliação e aprimorada. Na experiência aprimorada, **Tópicos** foram renomeados para **Subcategorias**. Os tópicos existentes são preservados e aparecem como subcategorias em sua categoria correspondente após a atualização.

![Gerenciar a guia Categorias com uma lista de categorias, contagens de prompts e mercados](/help/dashboards/assets/brands-management-categories.png)

## Gerenciar tags personalizadas {#manage-custom-tags}

>[!IMPORTANT]
>
>Tags personalizadas estão disponíveis somente para clientes do Adobe Brand Visibility que pagam.

As tags personalizadas permitem rotular os prompts na Biblioteca de Prompts com seus próprios termos. Em seguida, você pode encontrar, filtrar e gerenciar grupos de prompts que são importantes para a sua equipe, além da Categoria e da Subcategoria que cada prompt já tem.

Você pode criar e manter marcas para cada marca no **Gerenciamento de marcas**. Você os atribui a prompts na **Biblioteca de Prompts** ou ao rastrear novos prompts a partir da **Visão Geral da Visibilidade**, da **Pesquisa de Prompt** e da **Comparação de Mercado**.

### O que são tags personalizadas? {#what-are-custom-tags}

Uma tag personalizada é um rótulo que você define e anexa a prompts. Cada prompt pode ter várias tags e a mesma tag pode ser usada em vários prompts.

As tags podem ter dois níveis:

* **Marca**: um rótulo de nível superior, por exemplo, Linha de produto.
* **Subtag**: um rótulo aninhado com uma tag, por exemplo Linha de produto › Espresso e Linha de produto › Preparação fria.

As tags pertencem a uma marca. Ao criar uma tag, você escolhe os mercados da marca (país e idioma) onde ela está disponível.

#### Tags personalizadas comparadas com categorias {#custom-tags-compared-with-categories}

Veja abaixo uma pequena comparação entre categorias e tags personalizadas:

|  | Categoria e subcategoria | Tags personalizadas |
|---|---|---|
| **Finalidade** | Agrupar prompts por uma área de foco comum. | Rotule os prompts de qualquer dimensão que sua equipe precise. |
| **Obrigatório** | Cada prompt tem uma categoria. A subcategoria é opcional. | Opcional. |
| **Quantos por prompt** | Uma categoria e no máximo uma subcategoria. | Várias tags por prompt. |
| **Onde você os gerencia** | Guia **Categorias** no Gerenciamento de marcas. | Guia **Marcas** no Gerenciamento de marcas. |

Use tags personalizadas para:

* O grupo fornece prompts da maneira que melhor se adapta à sua equipe (independentemente da categoria).
* Filtre a Biblioteca de Prompts para os prompts que pertencem a um grupo específico.
* Aplique ou remova um rótulo em vários prompts de uma só vez.
* Mantenha os termos de sua organização ao importar ou exportar prompts como CSV.
* Rotule novos prompts enquanto os rastreia, para que eles sejam organizados desde o início.

### Como as tags personalizadas funcionam {#how-custom-tags-work}

* Um administrador cria as marcas e submarcas de uma marca no **Gerenciamento de Marcas**.
* Os usuários atribuem marcas a prompts na **Biblioteca de Prompts**: um prompt por vez, em massa ou por meio de importação de CSV.
* Ao rastrear novos prompts de **Visão Geral da Visibilidade**, **Pesquisa de Prompt** ou **Comparação de Mercado**, você pode adicionar tags na mesma caixa de diálogo.
* Na Biblioteca de Prompts, a coluna **Marcas** mostra as marcas de cada prompt e o filtro **Marcas** restringe a lista aos prompts que têm as marcas escolhidas.

Lembre-se do seguinte ao trabalhar com tags personalizadas:

* Para criar, editar ou excluir marcas, vá para **Configuração** > **Gerenciamento de Marcas**, abra uma marca e selecione a guia **Marcas**.
* Para atribuir marcas a solicitações e filtrar por marca, vá para **Gerenciamento de Solicitações** > **Biblioteca de Solicitações**.

Você precisa de permissão para editar a configuração da marca para gerenciar tags ou alterar as tags nos prompts. Os usuários sem permissão podem ver tags, mas não podem alterá-las.

### Gerenciar tags no Gerenciamento de marcas {#manage-tags-in-brands-management}

A guia **Marcas** lista todas as marcas da marca. Para cada tag, a tabela mostra:

* **Nome**: o nome da marca. Expanda uma tag para ver suas subtags.
* **Solicitações**: o número de solicitações que usam a marca. Para uma tag com subtags, isso inclui prompts marcados com suas subtags.
* **Mercados**: os mercados onde a marca está disponível.
* **Ações**: editar ou excluir a marca.

Use o campo de pesquisa acima da tabela para localizar uma tag por nome.

![Guia Marcas no Gerenciamento de marcas listando marcas e submarcas com contagens de prompts, mercados e ações de edição e exclusão](/help/dashboards/assets/brands-management-tags-tab.png)

#### Criar uma tag {#create-a-tag}

Para criar uma tag:

1. Vá para **Configuração** > **Gerenciamento de Marcas**.
1. Selecione o ícone de edição na marca.
1. Selecione a guia **Tags**.
1. Selecione **Adicionar marca**.
1. Em **Name**, digite o nome da marca.
1. Em **Mercados**, selecione os mercados nos quais a marca deve estar disponível. **Todos os mercados** é selecionado por padrão.
1. Deixe a **marca pai** definida como **Nenhuma (marca de nível superior)**.
1. Selecione **Salvar**.

![Caixa de diálogo Adicionar marca com o nome Linha de produto, todos os mercados selecionados e nenhuma marca pai](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Criar uma subtag {#create-a-sub-tag}

Siga as etapas para criar uma marca e, em **Marca pai**, selecione a marca à qual a nova submarca pertence.

![Caixa de diálogo Adicionar marca com o nome Expresso e Linha de produto selecionados como marca pai](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Regras de nome de tag {#tag-name-rules}

Ao adicionar um nome de tag, esteja ciente das seguintes regras:

* Um nome pode ter até 100 caracteres.
* Os nomes podem conter letras, números, espaços e estes caracteres: `. & - $ + ' # , ?`
* Qualquer outro caractere é substituído por um espaço. Se o nome for alterado, a caixa de diálogo mostrará como ele será salvo, por exemplo `Will be saved as "Espresso Ristretto"`.
* Alguns nomes são reservados para rótulos de prompt integrados e não podem ser usados: categoria, tag, intenção, origem, tipo e origem.

#### Editar uma tag {#edit-a-tag}

Para editar uma tag:

1. Na guia **Marcas**, selecione o ícone de edição ao lado da marca.
1. Altere o **Nome**, os **Mercados** ou a **Marca pai**.
1. Selecione **Salvar**.

Você pode mover uma submarca para outra marca pai ou torná-la uma marca de nível superior selecionando **Nenhuma (marca de nível superior)**. Uma tag que tem subtags não pode ser movida para outra tag.

Ao renomear uma tag, os prompts que a usam mantêm a tag e mostram o novo nome.

>[!IMPORTANT]
>
>Se você limpar um mercado em **Mercados**, a marca e suas submarcas serão permanentemente excluídas desse mercado. Os prompts nesse mercado perdem a tag. A Adobe Brand Visibility solicitará sua confirmação antes de remover o mercado.

![Caixa de diálogo Editar marca mostrando um nome que será salvo com uma barra substituída por um espaço](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Excluir uma tag {#delete-a-tag}

Para excluir uma tag:

1. Na guia **Marcas**, selecione o ícone de exclusão ao lado da marca.
1. Revise a mensagem de confirmação. Ela lista os mercados dos quais a tag é excluída, quaisquer subtags excluídas com ela e o número de prompts que a usam.
1. Selecione **Excluir**.

A exclusão de uma tag a remove de todos os prompts que a usam. Os prompts em si não são excluídos e mantêm suas outras tags. A exclusão de uma tag também exclui todas as suas subtags.

![Caixa de diálogo de confirmação de exclusão listando o mercado e o número de prompts que usam a marca](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Atribuir tags na biblioteca de prompts {#assign-tags-in-the-prompt-library}

Para atribuir tags na Biblioteca de Solicitações, vá para **Gerenciamento de Solicitações** > **Biblioteca de Solicitações** e selecione a marca e o mercado. A coluna **Marcas** mostra as marcas em cada prompt. Quando um prompt tiver mais marcas do que cabe na coluna, selecione **+ mais** para ver todas.

![Solicitar biblioteca com uma coluna de marcas, um filtro de marcas e botões Atribuir marcas e Remover marcas](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Adicionar tags a um prompt {#add-tags-to-one-prompt}

Para adicionar tags a um prompt específico:

1. Na linha do prompt, selecione **Editar**.
1. Em **Marcas**, procure uma marca e selecione-a. Repita para adicionar mais tags.
1. Para remover uma marca, selecione **x** em seu rótulo.
1. Selecione **Salvar**.

Você também pode adicionar marcas ao criar um prompt com **Adicionar prompt**.

![Editar caixa de diálogo de prompt com o campo Marcas e duas marcas selecionadas](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Criar uma tag ao editar um prompt {#create-a-tag-while-you-edit-a-prompt}

Se a tag necessária ainda não existir, você poderá criá-la sem sair da caixa de diálogo:

1. Em **Marcas**, selecione **Criar marca**.
1. No painel **Nova marca**, digite um **Nome** e, para uma submarca, escolha uma **Marca pai**.
1. Selecione **Criar marca**. A nova tag é adicionada ao prompt.

Uma tag criada dessa maneira está disponível no mercado atual. Para disponibilizá-lo em outros mercados, edite-o em **Gerenciamento de marcas**.

![Editar caixa de diálogo de prompt com o painel Nova marca aberto](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Adicionar ou remover tags em vários prompts {#add-or-remove-tags-on-many-prompts}

Use **Atribuir marcas** e **Remover marcas** para alterar as marcas em vários prompts de uma só vez.

1. Escolha os prompts:
   * Para alterar prompts específicos, marque as caixas de seleção. Os botões mostram quantos prompts estão selecionados, por exemplo **Atribuir tags (4)**.
   * Para alterar todos os avisos na exibição atual, não marque caixas de seleção. A alteração se aplica a todos os prompts que correspondem à pesquisa e aos filtros atuais.
1. Selecione **Atribuir marcas** ou **Remover marcas**.
1. A caixa de diálogo confirma a quantos prompts a alteração se aplica. Selecione as tags a serem adicionadas ou removidas.
1. Selecione **Atribuir** ou **Remover**.

Quando a atualização termina, a caixa de diálogo mostra quantos prompts foram atualizados, inalterados ou com falha e lista todos os prompts com falha com o motivo. Se a atualização inteira falhar, selecione **Tentar novamente**.

![Caixa de diálogo Atribuir marcas com uma marca selecionada para 4 prompts](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![Caixa de diálogo de atualização de marcas mostrando o número de prompts atualizados, inalterados e com falha](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Filtrar prompts por tag {#filter-prompts-by-tag}

Para filtrar prompts por tag:

1. Na Biblioteca de Prompts, abra o filtro **Marcas**.
1. Selecione uma ou mais tags.

A lista mostra prompts que têm **qualquer** das tags selecionadas. Ao selecionar uma tag que tenha subtags, a lista também inclui prompts marcados com essas subtags. Para remover uma marca do filtro, selecione **x** em seu rótulo.

#### Importar e exportar tags com CSV {#import-and-export-tags-with-csv}

* **Exportar CSV** inclui uma coluna **de marcas** com as marcas de cada prompt.
* **Importar CSV** lê uma coluna **de marcas** opcional. As outras colunas são **prompt** e **category** (obrigatório) e **subcategory** (opcional).

Na coluna **tags**:

* Separe as marcas com um ponto e vírgula (`;`).
* Gravar uma submarca como `Tag > Sub-tag`.

Por exemplo: `Product line > Espresso; Campaign > Holiday 2026`

Se uma tag no arquivo ainda não existir, ela será criada durante a importação.

### Atribuir tags ao rastrear prompts {#assign-tags-when-you-track-prompts}

Ao acompanhar um tópico de **Visão geral da visibilidade**, **Pesquisa de Solicitação** ou **Comparação de Mercado**, você pode marcar os novos prompts na mesma etapa. Não é mais necessário abrir a Biblioteca de prompts posteriormente para marcá-los.

1. Abra a **Visão Geral da Visibilidade**, a **Pesquisa de Solicitação** ou a **Comparação de Mercado**.
1. Em um tópico ou linha de prompt, selecione **Rastrear**.

   ![Tabela de tópicos de Comparação de Mercado com um botão Rastrear em cada linha](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. Na caixa de diálogo, selecione os prompts a serem adicionados e escolha a **Marca**, **Mercado**, **Idioma** e **Categoria**. O campo **Marcas** é exibido depois que você escolhe a marca e o mercado.
1. Em **Marcas**, selecione uma ou mais marcas. Você também pode selecionar **Criar marca** para criar uma nova marca.
1. Selecione **Adicionar prompts**.

![Adicionar tópico à caixa de diálogo de configuração com o campo Marcas e uma marca selecionada](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Lembre-se destes pontos:

* As marcas selecionadas são aplicadas a **todos** os prompts adicionados nessa etapa. Para fornecer prompts a diferentes tags, rastreie-as separadamente ou altere suas tags posteriormente na Biblioteca de Prompts.
* As tags são específicas de uma marca e de um mercado. Se você alterar a marca ou mercado na caixa de diálogo, as tags selecionadas serão apagadas.
* Se um prompt rastreado já estiver na Biblioteca de Prompts, as tags desse prompt serão substituídas pelas tags selecionadas na caixa de diálogo. Se você não selecionar nenhuma tag, suas tags personalizadas existentes serão removidas.

### Limites de tag personalizada {#custom-tag-limits}

| Limite | Valor |
|---|---|
| Comprimento do nome da tag | 100 caracteres |
| Níveis de tag | Tag e um nível de subtag |
| Tags por prompt | 50, incluindo a categoria e a subcategoria do prompt |
| Tags em um filtro Biblioteca de Prompt | 50 |

Para obter mais informações sobre a Biblioteca de Solicitações, consulte [Biblioteca de Solicitações](/help/dashboards/prompt-management.md#prompt-library).

## Rastrear outras marcas {#track-other-brands}

É possível configurar marcas adicionais para fornecer contexto à sua Presença da marca.

Para cada marca rastreada, especifique:

* Nome da marca
* Site

O rastreamento de outras marcas permite que o Presença da marca compare seu desempenho com outras marcas no mesmo mercado.

![Guia de rastreamento de outras marcas com opções para carregar um CSV ou adicionar outra marca](/help/dashboards/assets/brands-management-track-other-brands.png)
