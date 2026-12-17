---
title: Práticas recomendadas para categorias, tópicos, prompts e outros
description: Otimize os insights do LLM ao configurar categorias, tópicos, prompts e outras marcas para acompanhar, incluindo concorrentes, para o monitoramento personalizado da marca e a análise de conteúdo estratégica.
feature: Best Practices, Customer Configuration
autotag-review: '2026-07-15T17:42:20.391Z'
TQID: 'https://experienceleague.adobe.com/nnLohajbU-fogbmBfGE5PUzdsoTJ5fjwW-ruVTjOWtM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: addf009e-030a-4310-8534-776a3e62ed48
    internal-label: Customer lifecycle
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: 9945af6b609ca568011b6a959f583cd1ed3a6bf4
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 86%
---
# Práticas recomendadas para configurar categorias, tópicos, prompts e outras marcas a serem monitoradas

Esta seção descreve as práticas recomendadas para a configuração de categorias, tópicos, prompts e outras marcas a serem monitoradas. Além disso, ela inclui informações sobre a biblioteca de prompts do setor, desenvolvida pela Adobe através de extensa pesquisa junto a especialistas do setor.

Essa configuração é uma etapa de introdução essencial. O que é decidido agora determina como as informações serão adaptadas ao seu contexto de negócios. Como as alterações nas categorias afetam seus dados históricos depende da versão do Adobe Brand Visibility usada:

* **Avaliação:** a alteração das categorias de prompt pode resultar em perda de dados históricos.
* **Pago (baseado na Semrush):** As atualizações de categoria e marca preservam a ID do prompt e os dados históricos, desde que você não exclua e adicione novamente os prompts.

>[!NOTE]
>
>Tags personalizadas agora estão disponíveis para clientes pagos (viabilizados pelo Semrush). Tags personalizadas são a abordagem recomendada para organizar e agrupar prompts, substituindo categorias e subcategorias herdadas. Para obter detalhes, consulte [Gerenciar marcas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags).

O painel [[!UICONTROL Gerenciamento de marcas]](/help/dashboards/brands-management.md) é onde você define como sua marca é monitorada e analisada na plataforma do Adobe Brand Visibility.

Aqui você pode personalizar categorias (como unidades de negócios ou linhas de produtos), acompanhar outras marcas e adicionar aliases para menções à marca, a fim de capturar todas as variações da sua marca nos prompts. Essa configuração garante que a plataforma personalize insights para o contexto empresarial, permitindo visibilidade, tráfego e análise de oportunidades precisos.

Por padrão, cada organização começa com uma marca ativa e outras marcas sugeridas para escolha.

![Gerenciamento de marcas - Navegação pelo aplicativo (experiência centrada na marca](/help/assets/brand-centric-experience/llmo-app-shell.png))

![Gerenciamento de marcas — visão geral da configuração](/help/assets/brand-centric-experience/brands-management-configuration.png)

Para configurar tópicos e prompts para uma marca específica, use o painel **Biblioteca de prompts**.

<!-- Add link to Prompt Library page when available-->

![Gerenciamento de solicitações](/help/assets/brand-centric-experience/prompts-management.png)

## Biblioteca de prompts do setor

Para ajudar na introdução a prompts e tópicos, a Adobe criou uma biblioteca de prompts do setor, desenvolvida por meio de pesquisas abrangentes com especialistas do setor e análise do comportamento em pesquisas com IA de mais de 6.000 clientes. Esta biblioteca identifica os tópicos e prompts mais relevantes com base em tendências específicas do setor, objetivos comerciais validados e padrões de pesquisa de clientes do mundo real.

Para usar a biblioteca de prompts do setor:

1. Navegue até o painel **Biblioteca de prompts**.
1. Selecione **Baixar biblioteca de prompts** para baixar o arquivo da biblioteca do Adobe Brand Visibility.
1. Revise os **Tópicos** e **Prompts** sugeridos para o setor da marca na respectiva guia e escolha as opções mais relevantes.
1. Revise a **coluna Estágio da jornada do cliente** para visualizar as opções de prompt no ciclo de vida do cliente (por exemplo: descoberta para conversão e para retenção). Os prompts de estágio inicial/topo do funil têm alta prioridade, mas também considere opções de estágio posterior para promover a retenção, habilitar o suporte ao cliente e assim por diante.
1. Modifique os tópicos ou prompts conforme necessário para melhor atender às suas metas e objetivos, antes de fazer upload deles para o Adobe Brand Visibility (por exemplo: adicione o nome da marca ou produto e uma terminologia consistente com a marca). Os prompts podem ser adicionados ao Adobe Brand Visibility manualmente ou por meio de upload em massa, usando o modelo *.csv* fornecido.

<!--![Industry prompt library download](/help/assets/best-practices/download-prompts.png) - add screenshot to steps-->

>[!TIP]
>
> Use uma combinação de prompts específicos do domínio recomendados pelo Adobe Brand Visibility para a configuração inicial e pela biblioteca de prompts do setor, a fim de criar sua estratégia de prompts.

### Fundação da pesquisa da biblioteca de prompts

A biblioteca de prompts do setor foi desenvolvida por meio de uma iniciativa de pesquisa abrangente que combina:

* **Customer intelligence:** análise do comportamento e das preferências na pesquisa com IA de mais de 6.000 clientes
* **Experiência no setor:** perspectivas de especialistas nos setores automotivo, serviços financeiros, saúde, telecomunicações e turismo.
* **Insights orientados por dados:** identificação de tópicos e padrões de consulta de alto impacto que impulsionam o engajamento e a conversão do cliente.

Principais tópicos pesquisados por clientes nos setores:

* **Automotivo:** solução de problemas automotivos, comparação de veículos e financiamento/arrendamento
* **Serviços financeiros:** pesquisa de produtos financeiros
* **Saúde:** busca de sintomas ou problemas de saúde, comparação de opções de tratamento, compreensão de resultados de laboratório ou termos médicos
* **Telecomunicações:** comparação de planos, termos contratuais e promoções e verificação da cobertura na região
* **Turismo: preparação, pesquisa e reserva de viagens**

Tendências do cliente em pesquisas com IA e comportamento de prompt nas ferramentas LLM:

* Os clientes preferem fazer perguntas e não usar as palavras-chave ao utilizar as ferramentas de pesquisa LLM.
* Eles usam as ferramentas de pesquisa LLM principalmente para pesquisa e descoberta em estágio inicial.
* Os clientes tendem a mencionar uma marca ou nome de produto específico em seus prompts.

## Práticas recomendadas para categorias

As categorias permitem organizar o conteúdo em unidades estratégicas de negócios ou agrupamentos lógicos. Elas são o bloco “onde o item pertence” e a estrutura organizacional de nível superior do conteúdo.

Ao decidir como configurar categorias, é necessário considerar suas metas e quem precisa agir de acordo com o que está relatando.

>[!IMPORTANT]
>
> Verifique se as categorias estão configuradas corretamente desde o início. Como as alterações nas categorias afetam seus dados históricos depende da versão do Adobe Brand Visibility usada:
>
> * **Avaliação:** a alteração das categorias de prompt pode resultar em perda de dados históricos.
> * **Pago (baseado na Semrush):** As atualizações de categoria e marca preservam a ID do prompt e os dados históricos, desde que você não exclua e adicione novamente os prompts.

>[!NOTE]
>
>Para clientes pagos (viabilizados pelo Semrush), as tags personalizadas estão disponíveis no geral e são a abordagem recomendada para organizar e agrupar prompts, substituindo categorias e subcategorias herdadas. Para obter detalhes, consulte [Gerenciar marcas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags).

Esta é uma visão geral dos tipos de abordagens possíveis de realizar e quando escolher uma abordagem específica:

| Abordagem | Descrição | Benefício |
|---------|----------|---------|
| Unidade estratégica de negócios (SBU) | Use essa abordagem se a organização for dividida por unidade de negócio (por exemplo: Consumidor, Empresas, Serviços). | Você obterá relatórios claros para cada linha de negócios e facilitará a prestação de contas. |
| Diretório de nível superior do site (URL_DIR) | Use se a arquitetura de informações do site refletir a propriedade (/products/, /support/, /docs/, /news/). | Isso fornecerá alinhamento com a forma como as equipes publicam e mantêm conteúdo. |
| Categoria do produto (ou serviço) | Use-a caso venda um catálogo (SKUs/serviços). | Você receberá visualizações de portfólio, análise de lacuna e respostas para a pergunta “qual categoria precisa de conteúdo?”. |

A decisão sobre como configurar categorias se baseia em uma pergunta: **Quem precisa agir no relatório?**

* Se você for *líder de negócios*, escolha a abordagem **SBU**.
* Se você for *proprietário(a) de conteúdo/da web*, escolha a abordagem **URL_DIR**.
* Se você for *gerente de merchandising/ofertas*, escolha a abordagem **Categoria do produto/serviço**.

<!--How do you pick a region? Or is that handled differently?-->

![Adição de categorias no Adobe Brand Visibility](/help/assets/best-practices/create-category1.png)

>[!IMPORTANT]
>
> * Escolha uma abordagem e siga-a.
> * É possível ter apenas **um** modelo de categoria por conta/marca. Não misture **SBU** e **URL_DIR** ao mesmo tempo.

<!--Can you mix Product/Service with these?-->

Exemplo:

| Tipo de site | Categoria | Exemplos de taxonomia de tópico |
|---------|----------|---------|
| Corporações com vários negócios | SBU | Pequeno conjunto de intenções (tutorial, solução de problemas, comparação, preços, política) |
| Site com foco em documentação/suporte | URL_DIR | Tutorial, solução de problemas, referência, notas de versão |
| Catálogo de comércio eletrônico/serviços | Produto/serviço | Comparação, análises, preços/disponibilidade, tutorial, solução de problemas |

## Práticas recomendadas para tópicos

Os tópicos ajudam a compreender a intenção do usuário. Eles mostram o que o usuário deseja. Eles permitem agrupar prompts com intenções do usuário semelhantes. Pense nisso como um conjunto de prompts relevantes.

>[!IMPORTANT]
>
>Os tópicos são universais em **todas** as categorias, o que significa que eles permanecem consistentes independentemente da categoria à qual estão atribuídos. Eles representam grupos de perguntas ou prompts que compartilham uma intenção em comum.

Ao decidir sobre os tópicos, crie uma lista simples e curta (máximo de 6 a 12). Por exemplo:

* Produtos/serviços
* Guia (configuração/uso)
* Solução de problemas e erros
* Comparação (X vs. Y; “melhor ... para ...”)
* Revisões e classificações
* Preços e disponibilidade
* Política e garantia
* Contato com o suporte
* Corporativo/notícias (se realmente precisar disso)

![Adição de tópicos no Adobe Brand Visibility](/help/assets/best-practices/add-new-topic1.png)

Ao criar a lista, considere o seguinte:

* Alguém consegue entender o tópico em cinco segundos a partir do texto do prompt? Caso contrário, renomeie e simplifique.
* Uma equipe diferente será responsável pela correção de tópicos diferentes? Em caso afirmativo, você escolheu tópicos úteis.

<!-- Last bullet point does not make sense. Clarification needed. Also not sure what is meant by "editor"?-->

Algumas dicas úteis adicionais:

* Use o conhecimento da sua empresa ou site para definir tópicos que se alinhem às metas estratégicas da marca
* Considere como sua marca se compara a outras marcas em tópicos específicos.

>[!IMPORTANT]
>
> * Mantenha os tópicos baseados na intenção e não na organização.
> * Não adicione categorias/filtros para marca/não marca/geográfico, pois você pode aplicar filtros especificamente para isso no painel **[!UICONTROL Presença da marca]**.
> * Os tópicos estão distribuídos em várias categorias. **Não é possível** definir tópicos únicos para cada categoria.
> * Um único prompt **pode** existir em vários tópicos ou categorias.

## Práticas recomendadas para prompts

Os prompts identificam as perguntas ou consultas específicas que clientes estão fazendo, o que pode afetar seus negócios. Estes são as perguntas ou consultas reais que os usuários inserem nos LLMs.

Certifique-se de revisar e atualizar os prompts regularmente para garantir que eles se alinhem às necessidades do cliente e às metas de negócios.

Práticas recomendadas para prompts:

* Agrupe prompts semelhantes com base no que as pessoas estão perguntando.
* Concentre-se nos prompts que são mais importantes para os clientes.
* Verifique se a marca tem uma boa chance de ser mencionada em determinados prompts.

>[!TIP]
>
>* É possível usar ferramentas como o Adobe Brand Visibility e o Google Search Console com filtros de regex para identificar estruturas de perguntas comuns (por exemplo: “como”, “o que”, “quando”, “onde”) e descobrir quais prompts as pessoas estão usando para visitar o site.
>* Para descobrir quais prompts são relevantes para o site ou marca, é possível usar dados de pesquisa no site, perguntas frequentes nas páginas de resultados do mecanismo de pesquisa ou até mesmo perguntar aos chatbots do LLM diretamente quais perguntas os clientes podem fazer sobre a marca.

## Práticas recomendadas para monitorar outras marcas

Rastrear outras marcas permite monitorar a visibilidade e as menções em respostas do LLM com respeito a prompts e tópicos importantes para sua empresa.

[!UICONTROL **Outras marcas a serem rastreadas**] está disponível em **Gerenciamento de marcas** > **Rastreamento de mercado** e permitem adicionar outras marcas, incluindo concorrentes, para rastrear a visibilidade delas em prompts e tópicos específicos.

Com a guia Monitorar outras marcas, é possível ver com que frequência outras marcas são mencionadas junto à sua marca em diferentes regiões e categorias e comparar a visibilidade delas com a sua.

>[!TIP]
>
>Analise regularmente menções e citações de concorrentes ou de outros para identificar áreas em que sua marca pode melhorar.

## Saiba mais

* [Gerenciamento de marcas](/help/dashboards/brands-management.md) é onde você configura suas categorias e outras marcas a serem rastreadas.
* [Gerenciar marcas personalizadas](/help/dashboards/brands-management.md#manage-custom-tags) descreve como clientes pagos criam e atribuem marcas personalizadas para organizar e agrupar prompts.
* O [Gerenciamento de Solicitações](/help/dashboards/prompt-management.md) é onde você configura seus tópicos e solicitações.
* As [Práticas recomendadas do Adobe Brand Visibility](/help/tutorials/best-practices.md) descrevem as práticas recomendadas para otimização de LLM

