---
title: Integração do Customer Journey Analytics
description: Saiba como conectar o Customer Journey Analytics (CJA) ao Adobe Brand Visibility para medir a descoberta orientada por IA, o engajamento de sites e os resultados de negócios no painel Tráfego de referência.
feature: Referral Traffic
source-git-commit: 5fbf99d1003739eb239cd7ad725c858ba5d7c853
workflow-type: tm+mt
source-wordcount: '1534'
ht-degree: 100%
---

# Integração do Customer Journey Analytics

A integração do Customer Journey Analytics (CJA) conecta o Adobe Brand Visibility aos dados do CJA da sua organização, permitindo medir como a descoberta orientada por IA se traduz em engajamento real no site, conversões e resultados de negócios. Depois que a integração for configurada, os dados estarão disponíveis no painel **Tráfego de referência** na guia **Impacto nos negócios**.

Após conectar o CJA, você poderá entender:

* O engajamento das páginas acessadas a partir de plataformas de IA.
* As tendências de tráfego e conversão associadas a referências de IA.
* Os resultados de receita e comércio, quando esses campos estiverem disponíveis na visualização de dados selecionada.
* O impacto do trabalho de otimização da visibilidade de IA e GEO no downstream.

## Disponibilidade {#availability}

A integração do CJA fica disponível depois de ser habilitada para a sua organização. Quando disponível, o **Customer Journey Analytics** aparece junto com o Adobe Analytics e o GA4 no seletor de provedor de análise em **Gerenciamento de marcas > Analytics**.

O acesso ao CJA é separado do acesso ao Adobe Brand Visibility. O usuário conectado do Adobe deve ter um direito ativo ao CJA e acesso à visualização de dados necessária na mesma organização IMS que o site selecionado do Adobe Brand Visibility.

## Antes de começar {#before-you-begin}

Para concluir a conexão, é necessário:

* Uma Adobe ID com acesso ativo ao Customer Journey Analytics.
* Acesso à visualização de dados do CJA que você deseja conectar.
* Acesse na mesma organização IMS que o site do Adobe Brand Visibility selecionado.
* Permissão para gerenciar a configuração no Adobe Brand Visibility (caso contrário, a configuração ficará visível, mas suas ações serão desabilitadas).

Você **não** precisa criar um projeto Adobe Developer Console, configurar uma credencial de Servidor para Servidor, fornecer uma conta técnica ou inserir uma ID de cliente ou Segredo do cliente. O Adobe Brand Visibility usa seu logon existente da Adobe para descobrir as visualizações de dados do CJA às quais você já tem acesso, portanto, nenhuma janela separada de OAuth ou ciclo de consentimento é necessário.

## Conectar o Customer Journey Analytics ao painel Tráfego de referência {#connect}

O fluxo de conexão começa no painel [Tráfego de referência](/help/dashboards/referral-traffic.md) da seguinte maneira:

1. Abra o painel **Tráfego de referência** no Adobe Brand Visibility. A visualização padrão é **Insights de tráfego**.

1. Selecione a guia **Impacto nos negócios**. Se nenhum provedor de análise estiver conectado, um banner será exibido: **Conecte-se para ver o impacto nos negócios**, com **Conecte-se ao Analytics**.

   ![Tráfego de referência, guia Impacto nos negócios com o banner Conectar para ver o impacto nos negócios](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Selecione **Conectar ao Analytics**, que o direcionará automaticamente para **Gerenciamento de marcas > Analytics**. No seletor de Provedores de análise, selecione **Conectar ao Customer Journey Analytics**.

   ![Seletor de provedores de análise no Gerenciamento de marcas, com Adobe Analytics, Google Analytics 4 e Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Se solicitado, selecione **Fazer logon** e autentique com a Adobe ID que tem acesso ao CJA na organização IMS do site e selecione **Conectar**. O Adobe Brand Visibility descobre as visualizações de dados do CJA disponíveis por meio do acesso existente da Adobe e as agrupa por conexão do CJA quando essas informações estão disponíveis.

   ![Etapa de conexão do Customer Journey Analytics com o botão Conectar](/help/dashboards/assets/brands-management-cja-connect.png)

1. Revise a **Visualização de Dados** sugerida. O Adobe Brand Visibility pré-seleciona uma visualização de dados recomendada quando possível; você pode selecionar uma diferente.

   ![Seletor de exibição de dados agrupado por conexão do CJA](/help/dashboards/assets/brands-management-cja-select-data-view.png)

1. Revise o **Mapeamento de campo** sugerido. As IDs de componentes do CJA variam de acordo com a visualização de dados, portanto, o Adobe Brand Visibiliza mapeia as dimensões e métricas da visualização de dados selecionada para os campos usados pelo Impacto nos negócios. Confirme todos os mapeamentos necessários:

   * Dimensões necessárias: **URL da página**, **Domínio de referência**, **País** e **Tipo de dispositivo**.
   * Métricas necessárias: **exibições de página**, **Visitas** e **Visitantes**.
   * Opcionalmente, inclua campos adicionais disponíveis na visualização de dados, como Receita, Pedidos, Unidades, Carrinhos, Check-outs, Tempo gasto, Entradas, Saídas e Devoluções.

   ![Mapeamento de campos obrigatório entre os campos de Impacto nos negócios e os componentes do CJA](/help/dashboards/assets/brands-management-cja-review-required-mapping.png)

1. Selecione **Salvar e habilitar**. Depois de salvar, a configuração mostra o status **Conectado**. Selecione **Ir para o painel Tráfego de referência** para retornar a **Tráfego de referência > Impacto nos negócios**.

   ![Configuração do Adobe Brand Visibility mostrando o status Conectado do Customer Journey Analytics](/help/dashboards/assets/brands-management-cja-connected.png)

>[!NOTE]
>
>As visualizações de dados e os mapeamentos de campos sugeridos são apenas recomendações. Revise-os antes de salvar, especialmente quando a visualização de dados usar nomes de componentes XDM personalizados.

### Depois que você se conectar {#after-connect}

* Na primeira ativação, o Adobe Brand Visibility preenche retroativamente as **últimas quatro semanas completas do calendário** e a **semana atual do calendário até o dia anterior**.
* Após o preenchimento retroativo, os dados são atualizados **diariamente** com um pull do **dia anterior completo**.
* Quando uma configuração existente do CJA é atualizada (por exemplo, para alterar a visualização de dados), o Adobe Brand Visibility atualiza a semana atual do calendário, preservando as semanas históricas carregadas anteriormente.

>[!NOTE]
>
>O preenchimento retroativo inicial pode levar algumas horas. O painel Impacto nos negócios começa a ser preenchido progressivamente à medida que os dados chegam; nenhuma ação é necessária enquanto o preenchimento retroativo é executado.

## Como funciona {#how-it-works}

### Modelo de conexão

A conexão usa seu logon existente do Adobe IMS para confirmar o acesso ativo ao CJA na organização IMS do site selecionado e descobrir as visualizações de dados que você está qualificado a usar. As credenciais gerenciadas pela Adobe executam as leituras agendadas da API do CJA no back-end do Adobe Brand Visibility; você nunca cria ou envia credenciais e seu token de acesso do Adobe não é mantido na programação de ingestão. A conexão não concede o novo acesso ao CJA; ela apenas expõe as visualizações de dados já disponíveis para você.

### Visualização de dados e mapeamento de campo

As visualizações de dados do CJA podem expor o mesmo conceito de negócios em IDs de componente XDM diferentes, portanto, o Adobe Brand Visibility sugere um mapeamento dos componentes da visualização de dados selecionada para um esquema estável de Impacto nos negócios durante a configuração. Os mapeamentos necessários devem ser confirmados antes que a integração possa ser habilitada.

| Campo de Impacto nos negócios | Componente do CJA selecionado durante a configuração |
| --- | --- |
| URL da página | Dimensão que contém o URL ou o identificador da página |
| Domínio referenciador | Dimensão que contém o host ou domínio referenciador |
| País | Dimensão que contém o país do visitante |
| Tipo de dispositivo | Dimensão que contém a categoria ou o tipo do dispositivo |
| Visualizações de página | Métrica que representa as visualizações de página |
| Visitas | Métrica que representa visitas ou sessões |
| Visitantes | Métrica que representa visitantes |

Os mapeamentos opcionais (Receita, Pedidos, Unidades, Carrinhos, Check-outs, Tempo gasto, Entradas, Saídas, Devoluções e campos semelhantes) são incluídos apenas quando habilitados e disponíveis na visualização de dados selecionada.

### Como o tráfego de LLMs é identificado

O Adobe Brand Visibility usa a dimensão **Domínio referenciador** mapeada para identificar o tráfego proveniente de plataformas de IA compatíveis. Diferentemente da integração do Adobe Analytics, esse fluxo não depende da classificação do tipo de referenciador do Adobe Analytics. A lista de domínios referenciadores compatíveis é mantida pela Adobe e pode se expandir ao longo do tempo.

### Dados ingeridos {#data-ingested}

Cada baixa programada recupera dados agregados do relatório do CJA para o mapeamento de campo configurado.

**Dimensões obrigatórias**

* Dimensão URL da página selecionada
* Domínio referenciador
* País
* Tipo de dispositivo

**Métricas obrigatórias**

* Visualizações da página
* Visitas
* Visitantes

**Métricas opcionais, quando mapeadas e habilitadas**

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

A disponibilidade do campo depende da visualização de dados selecionada do CJA. Um campo opcional que não está mapeado nunca é solicitado ao CJA.

### Como a Adobe Brand Visibility usa esses dados

Este conjunto de dados alimenta os insights de Impacto nos negócios para:

* Desempenho de referências do LLM no nível da página.
* Desempenho referenciador entre fontes de IA.
* Tendências de país e dispositivo.
* Resultados de engajamento e comércio, quando esses campos são mapeados.
* Tendências diárias e semanais do tráfego.

## Perguntas frequentes {#faq}

P: Preciso de uma conta técnica, ID do cliente ou Segredo do cliente?

Não. Use seu logon existente da Adobe. O Adobe Brand Visibility gerencia as credenciais usadas para leituras programadas da API do CJA.

P: A conexão abre uma janela OAuth separada?

Não. A integração do CJA usa a sessão da Adobe já ativa no Adobe Brand Visibility.

P: Por que o Customer Journey Analytics não aparece no seletor de provedores?

A integração precisa estar habilitada para sua organização. Se estiver disponível, mas não for exibido, entre em contato com o representante da Adobe ou com a equipe de suporte.

P: Por que minha visualização de dados não aparece?

Confirme se a Adobe ID conectada tem acesso ativo ao CJA, se a visualização de dados pertence à mesma organização IMS que o site do Adobe Brand Visibility selecionado e se você pode acessar essa visualização de dados diretamente no CJA. Após as alterações de acesso, saia e entre novamente, se necessário, e selecione **Conectar** novamente.

P: Por que Salvar e habilitar está desabilitado?

Cada dimensão e métrica necessária deve ter um mapeamento e você precisa de permissão para gerenciar a configuração no Adobe Brand Visibility.

P: Posso alterar o mapeamento de campos sugerido?

Sim. As sugestões são preenchidas previamente por conveniência. Selecione um componente do CJA compatível diferente para qualquer campo antes de salvar. Campos obrigatórios não podem ser omitidos; campos opcionais podem ser habilitados ou desabilitados.

P: Quais dados são coletados ou armazenados?

Consulte [Dados ingeridos](#data-ingested) acima. O Adobe Brand Visibility recupera resultados agregados de relatórios do CJA para as dimensões e métricas selecionadas durante a configuração. Ele não solicita linhas brutas no nível do evento por meio dessa integração.

P: Os identificadores de usuários são ingeridos?

Não. O Adobe Brand Visibility não solicita ECID, endereço IP, ID de cookie ou ID de dispositivo por meio dessa integração.

P: URLs completos, strings de consulta ou conteúdo de páginas são ingeridos?

O valor retornado para a dimensão URL da página selecionada depende de como a visualização de dados do CJA está configurada. Ela pode conter um URL completo, caminho, nome de página ou outro identificador de página. O conteúdo da própria página nunca é ingerido.

P: Com que frequência os dados são atualizados?

Os dados são atualizados **diariamente** (dia anterior completo após a conclusão do preenchimento retroativo).

P: Os dados históricos são preenchidos retroativamente?

Sim. A configuração inicial preenche retroativamente as últimas quatro semanas completas do calendário e a semana atual até o dia anterior. Veja também [Depois de se conectar](#after-connect).

P: Posso alterar a visualização de dados posteriormente?

Sim. Selecione **Reconfigurar** no resumo conectado, escolha uma visualização de dados diferente, revise o mapeamento de campos e salve novamente.
