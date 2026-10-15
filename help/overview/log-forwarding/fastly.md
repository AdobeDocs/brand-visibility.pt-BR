---
title: Encaminhamento de logs - Fastly
description: Saiba como encaminhar logs da CDN do Fastly para o bloco S3 da Adobe para fins de coleta de dados de tráfego agêntico no Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:51:11.580Z'
TQID: 'https://experienceleague.adobe.com/HPUxzfbvA4DtdNmjgTMvVVv-WqtjPcAUeZmg8JdvL-s'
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
source-wordcount: '390'
ht-degree: 100%
---

# Encaminhamento de logs: Fastly {#log-forwarding-fastly}

Esta página explica como encaminhar logs de CDN do Fastly para o bloco S3 da Adobe para coleção de dados de tráfego agêntico. Você utilizará a página de configuração da CDN do Adobe Brand Visibility para realizar a integração com o Adobe Brand Visibility. Após a conclusão do processo de integração, siga as etapas fornecidas nesta página para configurar o encaminhamento de logs no console web do Fastly.

## Etapa 1: integração no Adobe Brand Visibility {#step-1}

Na página do Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/):

1. Acesse **Gerenciamento de marcas**.

1. Clique no rótulo **CDN**.

   ![Gerenciamento de marcas - encaminhamento de log da CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Clique em **Começar**.
1. Ao lado de **Ativar insights de tráfego com IA**, clique em **Configurar**.

   ![Configurar](/help/overview/assets/log-forwarding/common/configure.png)
1. Selecione **Fastly (BYOCDN)**.

   ![Selecionar Fastly](/help/overview/assets/log-forwarding/fastly/fastly-select.png)
1. Clique em **Integrar**.

## Etapa 2: Criar um ponto de acesso S3 no Fastly {#step-2}

Para criar um ponto de acesso S3, no **Painel de controle do Fastly**:

1. No painel do Fastly, vá para **serviços de CDN** (não serviços de Computação).
1. Na área **Amazon Web Services S3**, clique em **Criar ponto de acesso**.
1. Preencha os campos **Criar um ponto de acesso do Amazon S3**:

| Texto | Descrição |
| --- | --- |
| **Nome** | Nome legível para o ponto de acesso. |
| **Posicionamento** | Padrão |
| **Formato do log** | Use a string de formato de log mostrada na seção **String de formato de log** abaixo. |
| **Formato de carimbo de data e hora** | `%Y-%m-%dT%H:%M:%S.000` |
| **Nome do bloco** | Copie o **Nome do bloco** da página de configuração do Adobe Brand Visibility. ![Nome do bloco](/help/overview/assets/log-forwarding/fastly/fastly-bucket-name.png) |
| **Domínio** | Copie o **Nome do domínio** da página de configuração do Adobe Brand Visibility. ![Nome do domínio](/help/overview/assets/log-forwarding/fastly/fastly-domain-name.png) |
| **Método de acesso** | **Credenciais do usuário** |
| **Credenciais do usuário** | Copie a **Chave de acesso** e a **Chave secreta** da página de configuração do Adobe Brand Visibility. ![Chaves de acesso](/help/overview/assets/log-forwarding/common/access-keys.png) |
| **Ponto** | `300` |

**String de formato de log:**

```json
{ "timestamp": "%{strftime(\{"%Y-%m-%dT%H:%M:%S%z"\}, time.start)}V", "host": "%{if(req.http.Fastly-Orig-Host, req.http.Fastly-Orig-Host, req.http.Host)}V", "url": "%{json.escape(req.url)}V", "request_method": "%{json.escape(req.method)}V", "request_referer": "%{json.escape(req.http.referer)}V", "request_user_agent": "%{json.escape(req.http.User-Agent)}V", "response_status": %{resp.status}V, "response_content_type": "%{json.escape(resp.http.Content-Type)}V", "client_country_code": "%{client.geo.country_name}V", "time_to_first_byte": "%{time.to_first_byte}V" }
```

>[!WARNING]
>
>Os gerenciadores de senhas podem preencher automaticamente o campo **Chave secreta** com a senha do Fastly. Se a integração do AWS falhar, insira a Chave secreta manualmente.

Após concluir as etapas acima, clique em **Opções avançadas** e defina:

| Texto | Descrição |
| --- | --- |
| **Caminho** | Copie o **Caminho** da página de configuração do Adobe Brand Visibility. ![Caminho](/help/overview/assets/log-forwarding/fastly/fastly-path.png) |
| **Selecionar um formato de linha de log** | Em branco |
| **Compactação** | Gzip |
| **Nível de redundância** | Padrão |
| **ACL** | Nenhum |
| **Criptografia no lado do servidor** | Nenhum |
| **Máximo de bytes** | 0 |

Depois de definir as opções avançadas:

1. Clique em **Criar** para criar o ponto de acesso.
1. No menu **Ativar**, selecione **Ativar na Produção** para implantar.

>[!NOTE]
>
>O Fastly transmite logs continuamente para o S3; o site e a API do S3 disponibilizam arquivos somente após a conclusão do upload.

### Exemplo de entrada de log {#example}

Veja abaixo um exemplo de string de formato para envio de dados ao Amazon S3:

```json
{
  "timestamp": "2026-02-10T05:05:36+0000",
  "host": "example.com",
  "url": "/my/path",
  "request_method": "GET",
  "request_referer": "https://example.com/my/other/path",
  "request_user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1",
  "response_status": 200,
  "response_content_type": "text/css; charset=utf-8",
  "client_country_code": "argentina",
  "time_to_first_byte": "0.138"
}
```
