---
title: Otimizar na borda – Akamai (BYOCDN)
description: Saiba como configurar o Akamai BYOCDN para a otimização na borda no Adobe Brand Visibility.
feature: Opportunities
autotag-review: '2026-07-15T17:40:02.356Z'
TQID: 'https://experienceleague.adobe.com/XlHpXbtxqPl-XQQKWeQc3rbsizCT7U0TF1bQkyv0iM8'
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
source-git-commit: 0ddc796d1683e40259ac967afd6ea53969eb3faa
workflow-type: tm+mt
source-wordcount: '1252'
ht-degree: 100%
---

# Akamai (BYOCDN)

Essa configuração roteia o tráfego agêntico (solicitações de bots de IA e agentes de usuário LLM) para o serviço de back-end do Edge Optimize (`live.edgeoptimize.net`). Visitantes humanos e bots de SEO continuam sendo atendidos a partir da sua origem normalmente. Para testar a configuração, após sua conclusão, procure o cabeçalho `x-edgeoptimize-request-id` na resposta.

**Pré-requisitos**

Antes de configurar as regras do Akamai Property Manager, certifique-se de que você tenha:

* Acesso ao Akamai Property Manager para o seu domínio.
* Uma chave de API da otimização na borda foi recuperada da interface do Adobe Brand Visibility. Para obter as etapas, consulte [Recuperar suas chaves de API](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key).
* (Opcional) Para testar o roteamento de preparo, consulte [Chave de API de preparo](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional).

## Opções de configuração

Há duas maneiras de configurar o Akamai para Otimizar na borda:

* [**Opção 1: configuração guiada no Adobe Brand Visibility (recomendado)**](#option-1-guided-setup-in-adobe-brand-visibility) — Use o Adobe Brand Visibility para implantar a configuração de roteamento.
* [**Opção 2: configuração manual**](#option-2-manual-setup) — Configure o roteamento no Akamai Property Manager.

## Opção 1: configuração guiada no Adobe Brand Visibility

>[!VIDEO](https://video.tv.adobe.com/v/3497591/?captions=por_br&quality=12&learn=on){transcript=true}

A configuração guiada requer um cliente da API do Akamai EdgeGrid em sua própria conta do Akamai, com **Property Manager (PAPI) — acesso de LEITURA-GRAVAÇÃO** ao grupo e ao contrato da propriedade de destino, além de permissão para ativar versões da propriedade nos ambientes de teste e produção do Akamai. O Adobe Brand Visibility usa essas credenciais somente para a configuração e não as armazena.

### Preparar o cliente de API Akamai EdgeGrid

Se você ainda não tiver um cliente de API adequado, crie um no Centro de controle do Akamai:

1. Abra **Administração > Identidade e acesso**.
2. Em **Usuários e clientes de API**, selecione **Criar cliente de API**.
3. Selecione **Eu**, depois **Avançado**. Limite o cliente ao **Property Manager (PAPI) — LEITURA-GRAVAÇÃO**, retenha somente o grupo alvo e o contrato, e confirme a permissão para ativação nos Ambientes de teste e produção.
4. Crie o cliente e, em seguida, baixe ou copie imediatamente o arquivo de credenciais. Você precisa do segredo do cliente, host da API, token de acesso e token do cliente. O segredo do cliente é exibido apenas uma vez.

![Criar um cliente de API no gerenciamento de identidade e acesso do Akamai](/help/assets/optimize-at-edge/akamai-iam-create-api-client.png)

![Restringir o cliente de API a LEITURA-GRAVAÇÃO no Gerenciador de propriedade (PAPI)](/help/assets/optimize-at-edge/akamai-iam-advanced-papi.png)

>[!NOTE]
>
>Armazene o arquivo de credenciais no gerenciador de segredos aprovado pela sua organização. A Adobe Brand Visibility não armazena essas credenciais; elas permanecem na sessão do navegador e são apagadas quando você fecha o painel de implantação.

### Implantar a configuração de roteamento

1. Abra a **Configuração da CDN** para o URL que deseja configurar.
2. Em **Implantar otimizações em agentes de IA**, selecione **Habilitar** se necessário.
3. Selecione **Implantar roteamento no Akamai (Beta)**.
4. Cole o arquivo das credenciais do EdgeGrid ou insira o segredo do cliente, o host da API, o token de acesso e o token do cliente individualmente e estabeleça a conexão.
5. Selecione a propriedade do Akamai, revise as alterações propostas e siga as etapas guiadas para implantar. Obtenha aprovação antes de ativar a nova versão da propriedade.

![Implantar roteamento no Akamai a partir do Adobe Brand Visibility](/help/assets/optimize-at-edge/akamai-llmo-ui-deploy-via-automation.png)

>[!NOTE]
>
>A configuração guiada está disponível como um recurso de acesso antecipado para contas elegíveis. Para obter assistência de integração, contate a equipe de contas da Adobe ou envie um email para [abv-at-edge@adobe.com](mailto:abv-at-edge@adobe.com).

## Opção 2: configuração manual

Use as etapas a seguir para configurar as regras do Akamai Property Manager manualmente.

**Configuração**

A seguinte regra do Akamai Property Manager roteia o tráfego agêntico da página HTML para o Edge Optimize. A configuração inclui as seguintes etapas:

### &#x200B;1. Definir critérios de roteamento (correspondência de tráfego HTML e Usuário-Agente)

Definir roteamento para os seguintes agentes de usuário:

```
 *AdobeEdgeOptimize-AI*
 *ChatGPT-User*
 *GPTBot*
 *OAI-SearchBot*
 *PerplexityBot*
 *Perplexity-User*
 *ClaudeBot*
 *Claude-User*
 *Claude-SearchBot*
```

>[!NOTE]
>
>Aplique a regra de roteamento Otimizar no Edge somente ao tráfego agêntico de página HTML. Uma configuração comum é usar os critérios do lado da solicitação, como **Extensão de arquivo**, para corresponder a `html` e `EMPTY_STRING` em URLs de página sem extensão. Se seu site fornece HTML de outros padrões de URL ou inclui rotas não relacionadas à página sem extensão, como pontos de acesso de API, refine a regra com critérios adicionais baseados em caminho.

![Definir critérios de roteamento](/help/assets/optimize-at-edge/akamai-step1-routing.png)

### &#x200B;2. Definir origem e comportamento do SSL

Definir origem como `live.edgeoptimize.net` e Corresponder SAN a `*.edgeoptimize.net`

>[!NOTE]
>
>Se a ativação de propriedade falhar depois que você adicionar a regra Otimizar na borda, verifique se a regra usa um modo de verificação SSL do servidor de origem diferente da regra padrão. Se isso acontecer, atualize a regra Otimizar na borda de forma que corresponda à regra padrão. Por exemplo, se a regra padrão usa **Configurações de plataforma**, use **Configurações de plataforma** aqui também. Se não conseguir usar a configuração necessária, entre em contato com o suporte da Akamai.

![Definir origem e comportamento do SSL](/help/assets/optimize-at-edge/akamai-step2-origin.png)

### &#x200B;3. Definir variável de chave de cache

Defina a variável de chave de cache `PMUSER_EDGE_OPTIMIZE_CACHE_KEY` como `LLMCLIENT=TRUE;X_FORWARDED_HOST={{builtin.AK_HOST}}`

![Definir variável de chave de cache](/help/assets/optimize-at-edge/akamai-step3-cachekey.png)

### &#x200B;4. Regras de armazenamento em cache

![Regras de armazenamento em cache](/help/assets/optimize-at-edge/akamai-step4-rules.png)

### &#x200B;5. Modificar cabeçalhos de solicitação de entrada

Defina os seguintes cabeçalhos de solicitação recebida:
`x-edgeoptimize-api-key` para a chave de API recuperada do Adobe Brand Visibility
`x-edgeoptimize-config` para `LLMCLIENT=TRUE;`
`x-edgeoptimize-url` para `{{builtin.AK_URL}}`

![Modificar cabeçalhos de solicitação de entrada](/help/assets/optimize-at-edge/akamai-step5-request.png)

### Permitir Otimização na borda por meio de regras de firewall (opcional)

{{waf-allowlist-setup}}

![Definir cabeçalho x-edgeotimize-fetcher-key no Gerenciador de Propriedade](/help/assets/optimize-at-edge/akamai-step10-fetcher-key.png)

>[!NOTE]
>
>Adicione também o agente de usuário `*AdobeEdgeOptimize/1.0*` e o cabeçalho `x-edgeoptimize-fetcher-key` à lista de permissões no Akamai Bot Manager.

### &#x200B;6. Modificar cabeçalhos de resposta de entrada

![Modificar cabeçalhos de resposta de entrada](/help/assets/optimize-at-edge/akamai-step6-response.png)

### &#x200B;7. Modificação da ID do cache

![Modificação da ID do cache](/help/assets/optimize-at-edge/akamai-step7-cacheid.png)

### &#x200B;8. Modificar cabeçalhos de solicitação de saída

Definir cabeçalho `x-forwarded-host` como `{{builtin.AK_HOST}}`

![Modificar cabeçalhos de solicitações de saída](/help/assets/optimize-at-edge/akamai-step8-outgoing-request.png)

### &#x200B;9. Failover do site

A configuração de failover do site tem duas partes: o comportamento de failover (configurado dentro da regra principal de roteamento da optimize-at-edge) e uma regra separada de cabeçalho de teste de failover.

#### 9a. Comportamento de failover do site (dentro da regra principal de roteamento da otimização-na-borda)

Dentro da regra de roteamento principal de Otimização na borda, crie uma regra secundária chamada **Comportamento de failover do site**. Defina-a como **Corresponder a todos** e adicione estes critérios:

* O **Código de status da resposta** está no intervalo de `400` a `599`.
* O **Tempo limite da origem** é `Yes`.

Adicione o comportamento de Failover do site e o trecho de XML avançado a essa regra filha.

>[!IMPORTANT]
>
>O trecho XML nesta etapa requer comportamento **Avançado**. Em alguns ambientes do Akamai, esse comportamento não está disponível para edição no autoatendimento. Se você não vir a opção **Avançado**, entre em contato com a equipe de conta do Akamai ou com o suporte do Akamai para habilitar a configuração necessária.

![Failover de site](/help/assets/optimize-at-edge/akamai-step9-failover.png)

Adicione o cabeçalho da solicitação `x-edgeoptimize-request` com o valor `fo` por meio de XML avançado:

```
<forward:availability.fail-action2>
<add-header>
<status>on</status>
<name>x-edgeoptimize-request</name>
<value>fo</value>
</add-header>
</forward:availability.fail-action2>
```

![Comportamentos de failover](/help/assets/optimize-at-edge/akamai-step9-failover-behaviors.png)

#### 9b. Regra de cabeçalho para teste de failover (regra irmã)

>[!IMPORTANT]
>
>Crie a regra **EdgeOtimize Failover – Cabeçalho de Teste** como uma **irmã** (no mesmo nível) das regras de roteamento — **não** aninhadas dentro delas. Na árvore de regras do Akamai Property Manager, a hierarquia deve ser semelhante a:
>
>```
>▼ Optimize at Edge                          ← parent rule
>   ▼ Optimize at Edge Routing                ← routing rule
>           Site Failover Behavior                ← child of the routing rule
>   EdgeOptimize Failover - Test Header       ← sibling of the routing rule
>```
>
>Isso garante que a regra de cabeçalho de teste de failover seja avaliada para **todas** as regras de roteamento, e não apenas para uma.
>
>Além disso, certifique-se de que a regra **Roteamento de otimização na borda** não seja substituída por nenhuma regra correspondente posterior que altere a origem, o comportamento de armazenamento em cache ou a ID de cache para as mesmas solicitações. Se outra regra correspondente redefinir esses comportamentos, o roteamento ou o armazenamento em cache da Otimização na borda poderá não funcionar como esperado.

Se o valor `x-edgeoptimize-request` do cabeçalho da solicitação for `fo`, defina o cabeçalho de resposta de saída `x-edgeoptimize-fo` como `true`.

![Regras de failover](/help/assets/optimize-at-edge/akamai-step9-failover-rules.png)

O failover do site garante que, se o Edge Optimize retornar um erro `4XX` ou `5XX`, a solicitação será automaticamente direcionada de volta para sua origem padrão para que o usuário final ainda receba uma resposta.

| Cenário | Comportamento |
| --- | --- |
| O Edge Otimize retorna `2XX` | A resposta otimizada é fornecida ao cliente. |
| O Edge Otimize retorna `4XX` ou `5XX` | A solicitação é roteada de volta para a origem padrão. |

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
| `x-edgeoptimize-fo` | Presente somente se houver um failover (valor: `true`) | Ausente |

O status do roteamento de tráfego também pode ser verificado na interface do Adobe Brand Visibility. Acesse **Configuração do cliente** e selecione a guia **Configuração da CDN**.

![Implantar otimizações em agentes de IA: concluído](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick-akamai.png)

{{return-to-overview}}
