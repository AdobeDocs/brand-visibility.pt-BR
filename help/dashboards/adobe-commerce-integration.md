---
title: Integração do Adobe Commerce
description: Saiba como conectar a Adobe Commerce Cloud ou o catálogo local, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer ou de terceiros ao [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# Conectar seu catálogo de comércio ao [!DNL Adobe Brand Visibility]

Conecte um catálogo de comércio ao [!DNL Adobe Brand Visibility] para que você possa revisar oportunidades de catálogo e gerenciar otimizações aprovadas. As etapas de conexão dependem do local onde o catálogo é gerenciado.

## Escolher um caminho de conexão

Use a tarefa que corresponde à origem do catálogo:

[!DNL Adobe Commerce] na infraestrutura de nuvem ou no catálogo local, um catálogo [!DNL Adobe Commerce Optimizer] ou um catálogo de terceiros assimilado em [!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud] ou uma implantação local ou  [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Plataforma de comércio de terceiros](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Pré-requisitos comuns

Antes de conectar um catálogo, confirme o seguinte:

- Sua organização está provisionada para [!DNL Adobe Brand Visibility].
- Você sabe qual marca e exibição de loja devem ser conectadas, incluindo o URL da loja.
- Os dados do catálogo e da loja podem ser acessados por meio da arquitetura de comércio selecionada.
- Você sabe se está configurando uma sandbox ou ambiente de produção, e o catálogo e [!DNL Adobe Brand Visibility] usam o ambiente pretendido.
- Um administrador do Commerce pode fornecer detalhes de acesso específicos da arquitetura. Para [!DNL Adobe Commerce Optimizer], fale com seu Gerente técnico de conta para concluir a conexão do locatário.

## Conectar sua Adobe Commerce Cloud ou no local ou catálogo do [!DNL Adobe Commerce as a Cloud Service] {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Configure uma conexão de exibição de repositório para que [!DNL Adobe Brand Visibility] possa acessar seu catálogo [!DNL Adobe Commerce]. Prepare o URL de exibição da loja, a ID do ambiente, o código do site, o código da loja e o código de exibição da loja.

1. No [!DNL Adobe Brand Visibility], no painel à esquerda, vá para **[!UICONTROL Configuração]** > **[!UICONTROL Gerenciamento de marcas]**.
1. Encontre a marca que deseja configurar e clique no ícone de lápis correspondente.

   ![Cartão de marca no Gerenciamento de marcas com o ícone de edição de lápis destacado](assets/brand-management-edit-icon.png)

1. Clique em **[!UICONTROL Gerenciar conexões]**.
1. Select na guia **[!UICONTROL Commerce]** e clique em **[!UICONTROL Adicionar exibição da loja]**.

   ![Formulário de configuração do Commerce com os campos URL de Exibição de Armazenamento, ID do Ambiente, Código do Site, Código de Armazenamento e Código de Exibição de Armazenamento obrigatórios](assets/abv-commerce-paas-config.png)

1. Insira a **[!UICONTROL URL de Exibição de Repositório]** necessária.

   Use o URL para a exibição de loja. Inclua qualquer localidade ou prefixo de caminho, como `https://brand.example.com/fr/`.

1. Insira a **[!UICONTROL ID de Ambiente]** necessária, que identifica o ambiente [!DNL Adobe Commerce] ao qual o [!DNL Adobe Brand Visibility] se conecta.

1. Insira o **[!UICONTROL Código do Site]**, **[!UICONTROL Código da Loja]** e **[!UICONTROL Código da Exibição da Loja]** necessários.

   Use os códigos para a exibição de site, loja e loja que você deseja conectar.

1. Se necessário, insira o **[!UICONTROL Nome do Host]** para sua instância [!DNL Adobe Commerce].

1. Se necessário, insira o **[!UICONTROL Ponto de Extremidade do Adobe Commerce]**, que é a URL da sua instância [!DNL Adobe Commerce].

1. Insira a **[!UICONTROL Chave de API]** usada para autenticar solicitações para [!DNL Adobe Commerce] APIs.

   Para copiar a chave, clique em **[!UICONTROL Copiar]**.

1. Clique em **[!UICONTROL Salvar]**.

### Descrições dos campos {#commerce-connection-fields}

| Texto | Descrição |
| --- | --- |
| [!UICONTROL Armazenar URL de Exibição] | Obrigatório. URL correspondente à exibição de armazenamento, incluindo qualquer local ou prefixo de caminho. |
| [!UICONTROL ID do ambiente] | Obrigatório. Identificador exclusivo do ambiente [!DNL Adobe Commerce] que a conexão acessa. |
| [!UICONTROL Código do Site] | Obrigatório. Código do site [!DNL Adobe Commerce]. |
| [!UICONTROL Armazenar código] | Obrigatório. Código para o armazenamento [!DNL Adobe Commerce]. |
| [!UICONTROL Código de Exibição da Loja] | Obrigatório. Código para a exibição de armazenamento [!DNL Adobe Commerce]. |
| [!UICONTROL Nome do Host] | Nome do host da instância [!DNL Adobe Commerce]. |
| [!UICONTROL Ponto de Extremidade do Adobe Commerce] | URL da instância [!DNL Adobe Commerce]. |
| [!UICONTROL Chave da API] | Chave de autenticação usada para acessar [!DNL Adobe Commerce] APIs. |

Para remover uma configuração de exibição de repositório, abra a entrada e clique em **[!UICONTROL Excluir]**.

### Confirmar disponibilidade do locatário e do ambiente

- Verifique se os projetos **sandbox** conectados não estão misturados com dados do Commerce **produção**, a menos que isso seja intencional.
- Alinhe as **funções de usuário** na Experience Cloud e no Commerce para que as pessoas que aprovam as ações de implantação tenham as permissões certas em ambos os lados.

Enriquecimentos de catálogo aprovados são aplicados diretamente ao catálogo [!DNL Adobe Commerce]. Otimizar na Edge fornece otimizações de PDP para agentes de IA na loja.

## Conectar seu catálogo de comércio do Adobe Commerce Optimizer ou de terceiros

Primeiro, abra a configuração do Commerce e adicione uma visualização de loja. Em seguida, siga a guia que corresponde à origem do catálogo. Para comércio de terceiros, a plataforma de terceiros permanece a fonte da verdade e o [!DNL Adobe Commerce Optimizer] fornece o catálogo intermediário usado pelo [!DNL Adobe Brand Visibility].

## Abra a configuração do Commerce {#open-commerce-configuration}

Use estas etapas para [!DNL Adobe Commerce Optimizer].

1. No [!DNL Adobe Brand Visibility], no painel à esquerda, vá para **[!UICONTROL Configuração]** > **[!UICONTROL Gerenciamento de marcas]**.
1. Encontre a marca que deseja configurar e clique no ícone de lápis correspondente.

   ![Cartão de marca no Gerenciamento de marcas com o ícone de edição de lápis destacado](assets/brand-management-edit-icon.png)

1. Clique em **[!UICONTROL Gerenciar conexões]**.
1. Select na guia **[!UICONTROL Commerce]** e clique em **[!UICONTROL Adicionar exibição da loja]**.

   ![Configuração do Commerce](assets/abv-commerce-config.png)

1. Insira a **[!UICONTROL URL de Exibição de Repositório]** (obrigatório).

   Use a URL de vitrine para essa exibição de loja, incluindo qualquer localidade ou prefixo de caminho (por exemplo, `https://brand.example.com/` ou `https://brand.example.com/fr/`).

1. Insira a **[!UICONTROL ID de Ambiente]** (obrigatória), que identifica o ambiente [!DNL Adobe Commerce Optimizer] ao qual [!DNL Adobe Brand Visibility] deve se conectar.
1. Opcional: Defina uma contagem máxima de caracteres para nomes ou descrições de produtos selecionando **[!UICONTROL Limitar máximo de caracteres para o nome do produto]** e **[!UICONTROL Limitar máximo de caracteres para a descrição do produto]** e inserindo os limites.

1. Clique em **[!UICONTROL Salvar]** para armazenar a configuração.

Depois de salvar, aguarde a conclusão de qualquer **sincronização inicial** ou trabalho de validação antes de confiar nos resultados de catálogo ou auditoria para essa exibição de armazenamento.

Para remover uma configuração de exibição de repositório, abra essa entrada e clique em **[!UICONTROL Excluir]**.

### Descrições dos campos

| Texto | Descrição |
| --- | --- |
| [!UICONTROL Armazenar URL de Exibição] | A URL pública da exibição de repositório [!DNL Adobe Brand Visibility] deve ser tratada como no escopo para fluxos de trabalho de catálogo e auditoria. |
| [!UICONTROL ID do ambiente] | Identificador exclusivo do ambiente [!DNL Adobe Commerce] que a conexão acessa. |
| Limite de caracteres do nome do produto | Contagem máxima de caracteres opcional para sugestões de nome de produto geradas. |
| Limite de caracteres da descrição do produto | Contagem máxima de caracteres opcional para sugestões de descrição de produto geradas. |

### Confirmar disponibilidade do locatário e do ambiente

- Verifique se os projetos **sandbox** conectados não estão misturados com dados do Commerce **produção**, a menos que isso seja intencional.
- Alinhe as **funções de usuário** na Experience Cloud e no Commerce para que as pessoas que aprovam as ações de implantação tenham as permissões certas em ambos os lados.

1. Confirme se o catálogo está disponível e sincronizado em [!DNL Adobe Commerce Optimizer].
1. Insira a **[!UICONTROL URL de Exibição de Loja]** da vitrine e clique em **[!UICONTROL Salvar]**.
1. Trabalhe com seu Gerente técnico de conta para conectar o catálogo [!DNL Adobe Commerce Optimizer] ao seu locatário [!DNL Adobe Brand Visibility] e, em seguida, verifique se os dados do catálogo e da loja estão disponíveis.

Os enriquecimentos de catálogo aprovados são armazenados em [!DNL Adobe Commerce Optimizer] como uma camada. Otimizar na Edge fornece otimizações de PDP para agentes de IA na loja.

## Próximas etapas

Depois de conectar seu [!DNL Adobe Commerce] na Nuvem ou no local, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer], ou um catálogo de terceiros ao [!DNL Adobe Brand Visibility], você pode desbloquear o catálogo e as oportunidades de listagem de páginas de produtos.

- [Oportunidade de enriquecimento do catálogo](./opportunities/enrich-product-catalog.md)
- [Oportunidade da página de detalhes do produto](./opportunities/enrich-product-detail-pages.md)
