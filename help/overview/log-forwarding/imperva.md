---
title: 'Encaminhamento de logs: Imperva'
description: Saiba como encaminhar logs da CDN da Imperva para o bloco S3 da Adobe para fins de coleta de dados de tráfego agêntico no Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:57:30.264Z'
TQID: 'https://experienceleague.adobe.com/l-DYz7pXzFDqZn1rnZWUOG9PpRqosq00LmGrlsOMqNk'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: dd952468-5202-43af-a365-6e0d2e67a703
    internal-label: BYOCDN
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
source-wordcount: '360'
ht-degree: 100%
---

# Encaminhamento de logs: Imperva {#log-forwarding-imperva}

Este guia explica como encaminhar logs da CDN da Imperva para o bloco S3 do Adobe para coleção de dados de tráfego agêntico. Você utilizará a página de configuração da CDN do Adobe Brand Visibility para realizar a integração com o Adobe Brand Visibility. Depois que o processo de integração estiver concluído, siga as etapas fornecidas nesta página para configurar o encaminhamento de logs a partir do console web da Imperva.

## Etapa 1: integração no Adobe Brand Visibility {#step-1}

Na página do Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/):

1. Acesse **Gerenciamento de marcas**.

1. Clique no rótulo **CDN**.

   ![Gerenciamento de marcas - encaminhamento de log da CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Clique em **Começar**.
1. Ao lado de **Ativar insights de tráfego com IA**, clique em **Configurar**.

   ![Configurar](/help/overview/assets/log-forwarding/common/configure.png)
1. Selecione **Imperva (BYOCDN)**.

   ![Selecionar Imperva](/help/overview/assets/log-forwarding/imperva/imperva-select.png)
1. Clique em **Integrar**.

## Etapa 2: configurar o encaminhamento de logs na Imperva {#step-2}

No [console da Imperva](https://my.imperva.com):

>[!NOTE]
>
>Os logs devem ser enviados diariamente.

1. Faça logon na sua conta da Imperva em [https://my.imperva.com](https://my.imperva.com).

2. Na barra lateral, vá para **Logs** > **Configuração de log** (ou **Integração de log**).

3. Selecione **Amazon S3 ARN** como o tipo de conexão (destino de log).

4. Insira o seguinte:

   | Texto | Descrição | Nota |
   |---|---|---|
   | **Nome da conexão** | Um nome descritivo para a conexão (por exemplo, registros de produção S3). É possível renomear o padrão. | |
   | **Caminho** | Localização da pasta onde os arquivos de log são armazenados. Use o formato `<Amazon S3 bucket name>/<log folder>`. Por exemplo: `MyBucket/MyImpervaLogFolder`. | `Amazon S3 bucket name` é o **Nome do bloco** na página de configuração do Adobe Brand Visibility. ![Nome do bloco](/help/overview/assets/log-forwarding/imperva/imperva-bucket-name.png) A pasta de logs é o **Caminho** da página de configuração do Adobe Brand Visibility. ![Caminho](/help/overview/assets/log-forwarding/imperva/imperva-path.png) |

5. Clique em **Testar conexão**. A Imperva executa um teste completo no qual um arquivo de teste (sem dados reais) é enviado para a pasta designada e, em seguida, removido quando a transferência é concluída.

   - **Disponível**: os detalhes de armazenamento são válidos; você pode configurar os logs para usar esta conexão.
   - **Indefinido**: os detalhes necessários estão faltando ou o teste falhou.

6. Clique em **Salvar** para armazenar a configuração.

7. Configure as opções de log (tipos de log, nível de log, formato, compactação) e **Níveis de log**. Você pode obter os valores na página de configuração do Adobe Brand Visibility.

   | Texto | Nota |
   |---|---|
   | Modo de integração de logs | ![Modo de integração de logs](/help/overview/assets/log-forwarding/imperva/imperva-log-integration-mode.png) |
   | Método de entrega | ![Método de entrega](/help/overview/assets/log-forwarding/imperva/imperva-delivery-method.png) |
   | Tipos de log | ![Tipos de log](/help/overview/assets/log-forwarding/imperva/imperva-log-types.png) |
   | Nível de log | ![Nível de log](/help/overview/assets/log-forwarding/imperva/imperva-log-level.png) |
   | Formato | ![Formato](/help/overview/assets/log-forwarding/imperva/imperva-format.png) |
   | Compactar logs | ![Compactar logs](/help/overview/assets/log-forwarding/imperva/imperva-compress-logs.png) |
