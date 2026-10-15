---
title: Encaminhamento de logs – CloudFront (AWS CLI)
description: Encaminhe os logs de CDN do CloudFront para o bloco do Adobe S3 usando a CLI do AWS para configuração e operações de entrega.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:46:48.888Z'
TQID: 'https://experienceleague.adobe.com/g3et1xycA6wCBl6hZ8CPVG9i0IppDN-SashlekY6pNM'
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 100%
---

# Encaminhamento de log: CloudFront (AWS CLI) {#log-forwarding-cloudfront-cli}

Esta página detalha como encaminhar logs de CDN do CloudFront para o bloco S3 do Adobe para a coleção de dados de tráfego agêntico. Você utilizará a página de configuração da CDN do Adobe Brand Visibility para realizar a integração com o Adobe Brand Visibility. Após a conclusão do processo de integração, siga as etapas fornecidas nesta página para configurar o encaminhamento de logs usando a [Interface de linha de comando do AWS](https://aws.amazon.com/pt/cli/) na [Etapa 2](#step-2-cli).

>[!NOTE]
>
> Este guia explica como configurar o encaminhamento de logs usando a [Interface de linha de comando do AWS](https://aws.amazon.com/pt/cli/). Se você quiser configurar o encaminhamento de logs usando a **Interface de usuário do CloudFront**, consulte [Encaminhamento de logs: CloudFront](/help/overview/log-forwarding/cloudfront.md).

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

<!--  ![AWS Account ID](/help/overview/assets/log-forwarding/cloudfront/cloudfront-aws-account.png)-->

1. Selecione **CloudFront (BYOCDN)**.

   ![Selecione CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-select.png)

1. Clique em **Integrar**.

<!-- ![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## Etapa 2: configurar o encaminhamento de log da CDN com o AWS CLI {#step-2-cli}

Configure o encaminhamento de logs da CDN com o AWS CLI da seguinte forma:

### Configurar credenciais do AWS CLI

Configurar credencial MAC do AWS CLI. Abra ~/.aws/credentials e insira os valores das variáveis abaixo:

```text
[LLMO]
aws_access_key_id=<VALUE_OF_ACCESS_KEY_ID>
aws_secret_access_key=<VALUE_OF_SECRET_KEY>
aws_session_token=<ONLY_IF_USING_SECURITY_TOKEN_SERVICE> ## Optional
```

### Testar a conexão

Execute o comando abaixo para testar a conexão:

```bash
aws sts get-caller-identity --profile LLMO
```

Exemplo de saída bem-sucedida:

```bash
aws sts get-caller-identity --profile LLMO
{
    "UserId": "AxxxxxxxxxxxP:user",
    "Account": "012345678912",
    "Arn": "arn:aws:sts::012345678912:assumed-role/klam-master-role-BatlY3dnPVinQLC/user"
}
```

### Inicializar variáveis

Substitua `REPLACEME123@AdobeOrg` pela ID da organização no Adobe IMS e execute o comando abaixo. A ID de saída deste comando será chamada de `TRANSFORM_IMS_ID`.

```bash
echo "REPLACEME123@AdobeOrg" | sed 's/@AdobeOrg$//' | tr '[:upper:]' '[:lower:]'
```

Insira os valores para `CUSTOMER`, `CDN_ID`, `ACCT1` e `TRANSFORM_IMS_ID` seguindo as diretrizes abaixo e execute os comandos do terminal.

```bash
export PROFILE1=LLMO
export REGION1=us-east-1
export CUSTOMER=<CUSTOMER_NAME> ## No Space, user letters,numbers and dash
export CDN_ID=<YOUR_CLOUDFRONT_DISTRIBUTION_ID>
export ACCT1=<YOUR_AWS_ACCOUNT_NUMBER>
export DELIVERY_DEST_ARN=arn:aws:logs:us-east-1:640168421876:delivery-destination:cdn-logs-<TRANSFORM_IMS_ID>  ## Replace TRANSFORM_IMS_ID with the output of the command above
```

<!--Use the **Delivery destination ARN** and org values from the Adobe Brand Visibility CDN configuration page if they differ from the pattern above.-->

### Criar a origem da entrega

No mesmo terminal em que a etapa 3 foi executada, execute o comando abaixo:

```bash
aws logs put-delivery-source --name llmo-cf-${CUSTOMER}-${CDN_ID} \
  --profile $PROFILE1 --region $REGION1 \
  --resource-arn arn:aws:cloudfront::${ACCT1}:distribution/${CDN_ID} \
  --log-type ACCESS_LOGS
```

>[!IMPORTANT]
>
>Se você receber o seguinte erro, procure a origem de entrega existente: *ocorreu um erro (ConflictException) ao chamar a operação PutDeliverySource: este ResourceId já foi usado em outra Origem de entrega nesta conta.*
>
>Para pesquisar a origem de entrega existente, execute este comando:
>
>```bash
>aws logs describe-delivery-sources --region us-east-1 \
>--query "deliverySources[?contains(resourceArns[0], '<CDN DistributionID>')]"
>```
>
>No próximo comando, use o nome da origem de entrega obtido nos resultados do comando acima.

### Criar a configuração de entrega

```bash
aws logs create-delivery \
  --profile "$PROFILE1" --region "$REGION1" \
  --delivery-source-name "llmo-cf-${CUSTOMER}-${CDN_ID}" \
  --delivery-destination-arn $DELIVERY_DEST_ARN \
  --s3-delivery-configuration '{"suffixPath":"/{yyyy}/{MM}/{dd}/{HH}"}' \
  --record-fields 'date' 'time' 'x-edge-location' 'cs-method' 'cs(Host)' 'cs-uri-stem' 'sc-status' 'cs(Referer)' 'cs(User-Agent)' 'time-to-first-byte' 'sc-content-type' 'x-host-header'
```

&lt;!--Alinhe `--record-fields` e `--s3-delivery-configuration` com a lista de campos e o sufixo de caminho mostrados na página de configuração da CDN do Adobe Brand Visibility se os valores da documentação ou do produto forem alterados.-->
