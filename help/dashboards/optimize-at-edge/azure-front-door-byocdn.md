---
title: Otimizar na borda – Azure Front Door (BYOCDN)
description: Saiba como configurar o Azure Front Door BYOCDN para a Otimização na borda no Adobe Brand Visibility.
feature: Opportunities
autotag-review: '2026-07-15T17:40:54.797Z'
TQID: 'https://experienceleague.adobe.com/fe-kultqzWQdRdcUjzfNs21UpL6m5zcoAmaQyMMv5kk'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '770'
ht-degree: 100%
---

# Azure Front Door (BYOCDN)

Essa configuração roteia o tráfego agêntico (solicitações de bots de IA e agentes de usuário LLM) para o serviço de back-end do Edge Optimize (`live.edgeoptimize.net`). Visitantes humanos e bots de SEO continuam sendo atendidos a partir da sua origem normalmente. Para testar a configuração, após sua conclusão, procure o cabeçalho `x-edgeoptimize-request-id` na resposta.

O Azure Front Door não executa código personalizado na borda. O roteamento está configurado usando um **Conjunto de regras** juntamente com um **grupo de origem** dedicado para Otimização na borda. O failover é realizado pelas investigações de integridade do grupo de origem com base em prioridades do Azure Front Door.

**Pré-requisitos**

Antes de configurar as regras de roteamento do Azure Front Door, verifique se você tem:

* Acesso ao perfil do Azure Front Door.
* Uma chave de API da otimização na borda foi recuperada da interface do Adobe Brand Visibility. Para obter as etapas, consulte [Recuperar suas chaves de API](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key).
* (Opcional) Para testar o roteamento de preparo, consulte [Chave de API de preparo](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional).

## Etapa 1: criar um grupo de origem para Otimização na borda

Seu perfil do Azure Front Door já tem um grupo de origem padrão que aponta para sua origem. Criar um grupo de origem **novo** para Otimização na borda:

* **Nome** `edge-optimize-origin-group`
* **Origens (failover baseado em prioridade):**
  * **Prioridade 1** — `live.edgeoptimize.net` (Cabeçalho do host de origem: `live.edgeoptimize.net`)
  * **Prioridade 2** — seu ponto de acesso de domínio (por exemplo, `www.example.com`). Isso é para failover: se a Otimização na borda não estiver íntegra, as solicitações serão roteadas para seu domínio, que entra novamente no Azure Front Door e é distribuído a partir de sua origem padrão.
* **Sondagens de integridade:** **Habilitadas**
  * Caminho: `/health/<your-domain>` (por exemplo, `/health/www.example.com`)
  * Protocolo: HTTPS
  * Intervalo: 225 segundos
* **Afinidade da sessão:** **Desabilitada**
* **Validação do nome da entidade do certificado:** **Habilitada**

![Otimização na borda do grupo de origem com duas origens baseadas em prioridade e investigações de integridade](/help/assets/optimize-at-edge/azure-front-door-origin-group.png)

>[!NOTE]
>
>O grupo de origem `edge-optimize-origin-group` mostra um aviso **&quot;Não associado&quot;** no portal. Isso é esperado — é referenciado por meio de uma substituição de rota do Conjunto de regras, não diretamente por uma rota.

## Etapa 2: configurar sua rota

Normalmente, uma rota padrão é criada com o perfil Azure Front Door. O Conjunto de regras (Etapa 3) substitui o grupo de origem para tráfego agêntico, portanto, nenhuma rota separada é necessária para a Otimização na borda.

## Etapa 3: criar o conjunto de regras

Vá para **Conjuntos de regras** > **Adicionar um conjunto de regras** e nomeie-o como `EORouting`. Adicione três regras nessa ordem.

![Conjunto de regras EORouting mostrando as regras de remoção de cabeçalhos e roteamento de bots](/help/assets/optimize-at-edge/azure-front-door-ruleset-routing.png)

### Regra 1: StripIncomingEOHeaders01

Remove os cabeçalhos de entrada da Otimização na borda para evitar falsificação. Nenhuma condição — aplica-se a todas as solicitações. Parar avaliação: **Desativado**.

**Ações** — Excluir o cabeçalho da solicitação para cada um dos seguintes:

* `x-edgeoptimize-url`
* `x-edgeoptimize-config`
* `x-edgeoptimize-api-key`
* `x-edgeoptimize-fetcher-key`

### Regra 2: EOGPTBotRootGET03

Rastreia solicitações de bot em caminhos de página do HTML para a Otimização na borda. Parar avaliação: **Ativado**.

**Condições** (todas devem corresponder):

* Método de solicitação: **Igual** `GET`
* Caminho da solicitação: **RegEx** `(^$|^.*/$|(^|.*/)[^./]+$|^.*\.html$)` (corresponde à raiz do site, caminhos que terminam em `/`, caminhos de página sem extensão e caminhos de `.html`)
* User-Agent: **Contém qualquer um dos seguintes** `chatgpt-user`, `gptbot`, `oai-searchbot`, `adobeedgeoptimize-ai`, `perplexitybot`, `perplexity-user`, `claudebot`, `claude-user`, `claude-searchbot`. Definir Transformação de string como **Converter para minúsculas**.
* `x-edgeoptimize-monitor`: **Não contém** `1`
* `x-edgeoptimize-request`: **Não contém nenhum dos seguintes** `failover`, `1`

**Ações**:

* Substituição do cabeçalho da solicitação `x-edgeoptimize-url` = `/{url_path}?{query_string}`
* Substituição do cabeçalho da solicitação `x-edgeoptimize-config` = `LLMCLIENT=TRUE;`
* Substituição do cabeçalho da solicitação `x-edgeoptimize-api-key` = `YOUR_API_KEY`
* Substituição do cabeçalho da solicitação `x-edgeoptimize-monitor` = `1`
* Substituição da configuração de roteamento: Grupo de origens → `edge-optimize-origin-group`, Protocolo de encaminhamento → Corresponder à solicitação recebida, Armazenamento em cache → **Desabilitado**

### Regra 3: HealthProbeRewrite03

Substitui as solicitações de investigação de integridade do Azure Front Door para que elas atinjam sua origem como `/` em vez de `/health/<domain>`. Isso permite que o Azure Front Door monitore a disponibilidade da Otimização na borda sem exigir um ponto de acesso de integridade dedicado na origem. Parar avaliação: **Ativado**.

![Regra de reescrita de investigação de integridade](/help/assets/optimize-at-edge/azure-front-door-ruleset-healthprobe.png)

**Condições** (todas devem corresponder):

* Caminho do URL de solicitação: **Começa com** `/health/`
* `x-fd-healthprobe`: **Contém** `1`

**Ações**:

* Regravação de URL — Padrão Source: `/health/`, Destino: `/`
* Substituição do cabeçalho de resposta `custom-origin-health` = `routed` (diagnóstico — pode ser removido após a verificação)
* Acrescentar cabeçalho da solicitação `user-agent` = ` AdobeEdgeOptimize/1.0` (adicione um espaço no início — o Azure Front Door acrescenta o valor exatamente como fornecido)
* Substituição de configuração de rota: Grupo de origem → `default-origin-group`, Protocolo de encaminhamento → Corresponder solicitação recebida, Armazenamento em cache → **Desabilitado**

## Etapa 4: associar o conjunto de regras à rota

Abra a rota, role até a seção **Regras** na parte inferior e selecione o conjunto de regras `EORouting` na lista suspensa. Se você tiver conjuntos de regras existentes, use **Mover para o início** para posicionar `EORouting` em **#1**. As regras de Otimizar na borda interceptam apenas o tráfego agêntico e as solicitações de loopback da Otimização na borda. Todo o restante do tráfego passa sem alterações para as outras regras. Salvar e aguardar propagação (aproximadamente 20 minutos).

## Permitir Otimização na borda por meio de regras de firewall (opcional)

{{waf-allowlist-setup}}

## Verificar a configuração

Após concluir a configuração, verifique se o tráfego de bots está sendo roteado para o Edge Optimize e se o tráfego humano permanece inalterado.

**1. Tráfego de bots de teste (deve ser otimizado)**

Simular uma solicitação de bot de IA usando um agente de usuário agêntico:

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

Uma resposta bem-sucedida inclui o cabeçalho `x-edgeoptimize-request-id`, confirmando que a solicitação foi roteada pelo Edge Otimize:

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. Teste o tráfego humano (NÃO deve ser afetado)**

Simule uma solicitação regular de navegador humano:

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

A resposta **não** deve conter o cabeçalho `x-edgeoptimize-request-id`. O conteúdo da página e o tempo de resposta devem permanecer idênticos aos de antes da habilitação da otimização na borda.

**3. Como diferenciar entre os dois cenários**

| Cabeçalho | Tráfego de bots (otimizado) | Tráfego humano (não afetado) |
|---|---|---|
| `x-edgeoptimize-request-id` | Presente — contém uma ID de solicitação exclusiva | Ausente |

{{verify-routing-status-in-ui}}

{{return-to-overview}}
