---
title: Otimização na borda - Servidor HTTP Apache
description: Saiba como configurar o servidor HTTP Apache (proxy reverso auto-hospedado) BYOCDN para a Otimização na borda no Adobe Brand Visibility.
feature: Opportunities
autotag-review: '2026-09-04T18:58:13.878Z'
TQID: 'https://experienceleague.adobe.com/aLGE49Om5xzB82qKeyhnRJADw5uCiKpV2ZQgPXH4Rqg'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a62895eac19cd3c94377f96db247ad1a834004c5
workflow-type: tm+mt
source-wordcount: '588'
ht-degree: 100%
---

# Servidor HTTP Apache

Essa configuração se aplica quando o Servidor HTTP Apache atua como proxy reverso na frente da sua origem (uma configuração auto-hospedada, **sem** o AEM Dispatcher). Ela roteia o tráfego agêntico (solicitações de bots de IA e agentes de usuário de LLM) para o serviço de back-end da Otimização na borda (`live.edgeoptimize.net`). Visitantes humanos e bots de SEO continuam sendo atendidos a partir da sua origem normalmente. Para testar a configuração, após sua conclusão, procure o cabeçalho `x-edgeoptimize-request-id` na resposta.

A integração é um conjunto de arquivos nativos do Apache `Include` — não há código nem worker para ser implantado. Você baixa três arquivos, define sua chave de API e adiciona duas linhas `Include` ao host virtual.

**Pré-requisitos**

Antes de configurar as regras de roteamento do Apache, certifique-se de ter:

* O servidor HTTP Apache 2.4 ou posterior com estes módulos habilitados: `proxy`, `proxy_http`, `ssl`, `rewrite`, `headers`, `env` e `setenvif`.
* Acesso à configuração do Apache (o `<VirtualHost>` do site) e a capacidade de recarregar o Apache.
* Uma chave de API da otimização na borda foi recuperada da interface do Adobe Brand Visibility. Para obter as etapas, consulte [Recuperar suas chaves de API](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key).
* (Opcional) Para testar o roteamento de preparo, consulte [Chave de API de preparo](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional).

## Configuração

**1. Baixar os arquivos de configuração**

Baixe os três arquivos de inclusão da Otimização na borda do [repositório de exemplos de código do Otimizar na borda](https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache) e coloque-os em um diretório no seu servidor Apache (por exemplo, `conf/oae/`):

| Arquivo | Propósito |
|------|---------|
| `oae-routing.conf` | Detecta bots de IA, injeta os cabeçalhos de Otimização na borda, roteia solicitações de página HTML para o back-end e configura o isolamento e o failover do cache. |
| `oae-failover.conf` | Reenvia a solicitação original para sua origem se o Otimizar na borda retornar um erro. |
| `domains.conf` | Habilita a Otimização na borda por domínio e armazena sua chave de API. |

Você não precisa modificar `oae-routing.conf` ou `oae-failover.conf` — use-os como estão.

**2. Habilite seu domínio e defina a chave de API (`domains.conf`)**

Edite `domains.conf` e adicione uma linha por cada domínio que você está habilitando. Substitua o host pelo seu domínio e `YOUR_API_KEY` pela chave da interface do Adobe Brand Visibility. Os domínios não listados são roteados para a origem sem alterações, portanto, você só pode habilitar um domínio por vez.

```
SetEnvIfExpr "%{HTTP_HOST} =~ m#(?i)^(www\.)?example\.com(:\d+)?$#" OAE_DOMAIN_ENABLED=1 OAE_API_KEY=YOUR_API_KEY
```

**3. Incluir os arquivos no host virtual**

Adicione as duas linhas `Include` ao `<VirtualHost *:443>` existente. O arquivo de roteamento vem **antes** das suas regras de reescrita e `ProxyPass` regras; o arquivo de failover vai **depois** delas. No exemplo abaixo, as linhas marcadas com `#NEWLINE` são as únicas linhas que você adiciona para Otimizar na borda — todo o restante (`ServerName`, `ProxyPass` e o restante) faz parte da sua configuração existente, sem alterações.

```
Define OAE_CONF_DIR conf/oae                       #NEWLINE  directory holding the OAE include files

<VirtualHost *:443>
    ServerName www.example.com

    Include "${OAE_CONF_DIR}/oae-routing.conf"     #NEWLINE  OAE routing — BEFORE your Rewrite & ProxyPass rules

    # --- your existing rewrite rules and ProxyPass to origin ---
    ProxyPass        "/" "https://www.example.com/"
    ProxyPassReverse "/" "https://www.example.com/"

    Include "${OAE_CONF_DIR}/oae-failover.conf"    #NEWLINE  OAE failover — AFTER your ProxyPass rules
</VirtualHost>
```

**4. Recarregar Apache**

Valide a configuração e recarregue o Apache para aplicar as alterações.

>[!NOTE]
>
>As respostas otimizadas para bots e as respostas humanas são armazenadas automaticamente em entradas separadas do cache (o arquivo de roteamento define `Vary: x-edgeoptimize-config`). Se o seu Apache já utiliza `mod_cache`, certifique-se de que ele tenha `CacheQuickHandler Off` para que a consulta ao cache seja executada após a definição dos cabeçalhos de Otimização na borda.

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
| `x-edgeoptimize-fo` | Presente somente se houver um failover (valor: `1`) | Ausente |

{{verify-routing-status-in-ui}}

{{return-to-overview}}
