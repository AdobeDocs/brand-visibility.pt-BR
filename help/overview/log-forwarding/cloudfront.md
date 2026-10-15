---
title: Encaminhamento de logs - CloudFront
description: Saiba como encaminhar logs da CDN do CloudFront para o bloco S3 da Adobe para fins de coleta de dados de tráfego agêntico no Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:47:22.372Z'
TQID: 'https://experienceleague.adobe.com/0aPeInYmcNRZLHUdABG2cEpT-dXb6GhEMoNUqMLMusY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '473'
ht-degree: 100%
---

# Encaminhamento de logs: CloudFront {#log-forwarding-cloudfront}

Esta página explica como encaminhar os logs da CDN do CloudFront para o bloco S3 da Adobe para coleção de dados de tráfego agêntico. Você utilizará a página de configuração da CDN do Adobe Brand Visibility para realizar a integração com o Adobe Brand Visibility. Após a conclusão do processo de integração, siga as etapas fornecidas nesta página para configurar o encaminhamento de logs no console do painel do CloudFront.

## Etapa 1: integração no Adobe Brand Visibility {#step-1}

Na página do Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/):

1. Acesse **Gerenciamento de marcas**.

1. Clique no rótulo **CDN**.

   ![Gerenciamento de marcas - encaminhamento de log da CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Clique em **Começar**.

   <!-- ![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png)-->

1. Ao lado de **Ativar insights de tráfego com IA**, clique em **Configurar**.

   ![Configurar](/help/overview/assets/log-forwarding/common/configure.png)

1. Insira a ID da sua **conta AWS**.

   ![ID da conta do AWS](/help/overview/assets/log-forwarding/cloudfront/cloudfront-aws-account.png)

1. Selecione **CloudFront (BYOCDN)**.

   ![Selecione CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-select.png)

1. Clique em **Integrar**.

   ![Botão Integrar](/help/overview/assets/log-forwarding/common/onboard-button.png)

## Etapa 2: habilitar registro padrão (console do CloudFront) {#step-2}

Para habilitar o registro padrão, no [Console de gerenciamento do AWS](https://aws.amazon.com/pt/console/):

1. Acesse o [console do CloudFront](https://console.aws.amazon.com/cloudfront/v4/home) e [atualize uma distribuição existente](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToUpdateDistribution.html#HowToUpdateDistributionProcedure).

1. Abra a guia **Registro**.

1. Selecione **Adicionar** e, em seguida, escolha o serviço no qual deseja receber os logs, neste caso, **Amazon S3**.

1. Para **Destino**, selecione ou crie o recurso. Insira o **nome do bloco**; você pode copiar o valor da página de configuração da CDN no Adobe Brand Visibility.

   ![Nome do bloco do CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-bucket-name.png)

1. Definir **Configurações adicionais**:

   - **Seleção de campos** — escolha os campos do arquivo de log. Consulte os campos obrigatórios na página de configuração da CDN no Adobe Brand Visibility.

     ![Seleção de campos do CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-field-selection.png)

   - **Particionamento**: copie o **sufixo do caminho** da página de configuração do Adobe Brand Visibility.

     ![Particionamento do CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-partitioning.png)

   - **Formato de saída** — o formato deve ser JSON.

     ![Formato de saída do CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-output-format.png)

1. Conclua as etapas para atualizar ou criar a distribuição.

1. Na página **Logs**, confirme se **Habilitado** aparece ao lado de distribuição.

## Habilite o registro padrão para entrega entre contas {#cross-account}

A **conta de origem** (com a distribuição do CloudFront) envia logs de acesso para a **conta de destino** (o bloco S3 mostrado na página de configuração da CDN no Adobe Brand Visibility). Ambas as contas devem ter as permissões corretas.

Por exemplo: a conta de origem `111111111111` envia logs para um bloco S3 na conta de destino`222222222222`. Você pode usar a [Interface de linha de comando do AWS](https://aws.amazon.com/pt/cli/).

>[!NOTE]
>
>Nos comandos abaixo, substitua o valor do ARN de destino da entrega (`arn:aws:logs:us-east-1:222222222222:delivery-destination:cloudfront-delivery-destination`) pelo valor do **ARN de destino da entrega** da página de configuração do Adobe Brand Visibility.

![ARN de destino de entrega](/help/overview/assets/log-forwarding/cloudfront/cloudfront-delivery-destination-arn.png)

### Configure a conta de origem {#source-account}

Em seguida, você precisa configurar a conta de origem:

1. **Criar uma origem de entrega** - substitua o nome e o ARN de distribuição:

   ```bash
   aws logs put-delivery-source --name s3-cf-delivery \
     --resource-arn arn:aws:cloudfront::111111111111:distribution/E1TR1RHV123ABC \
     --log-type ACCESS_LOGS
   ```

1. **Criar a entrega** - vincule a origem ao destino; use o ARN de destino da etapa &quot;Configurar a conta de destino&quot;:

   ```bash
   aws logs create-delivery --delivery-source-name s3-cf-delivery \
     --delivery-destination-arn arn:aws:logs:us-east-1:222222222222:delivery-destination:cloudfront-delivery-destination
   ```

1. **Verificar:**

   - Na conta de **origem**: console do CloudFront > sua distribuição > guia **Registro**. Em **Tipo**, você deverá ver a entrega de logs entre contas do S3.
   - Na conta de **destino**: console S3 > bloco. Você deve ver o prefixo (por exemplo, `MyLogPrefix`) e os logs nessa pasta.
