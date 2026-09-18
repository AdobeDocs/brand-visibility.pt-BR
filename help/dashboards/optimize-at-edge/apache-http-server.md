<?xml version="1.0" encoding="UTF-8"?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" xmlns:okp="okapi-framework:xliff-extensions" xmlns:its="http://www.w3.org/2005/11/its" xmlns:itsxlf="http://www.w3.org/ns/its-xliff/" version="1.2" its:version="2.0">
<file original="help/dashboards/optimize-at-edge/apache-http-server.md.mdsc" source-language="en-US" target-language="en-XX" datatype="x-text/markdown">
<body>
<trans-unit id="tu15" xml:space="preserve">
<source xml:lang="en-US">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</source>
<target xml:lang="en-XX">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</target>
</trans-unit>
<trans-unit id="tu1" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Optimize at Edge - Apache HTTP Server</source>
<target xml:lang="en-XX">Otimização na borda - Servidor HTTP Apache</target>
</trans-unit>
<trans-unit id="tu2" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Learn how to configure Apache HTTP Server (self-hosted reverse proxy) BYOCDN for Optimize at Edge in Adobe Brand Visibility.</source>
<target xml:lang="en-XX">Saiba como configurar o servidor HTTP Apache (proxy reverso auto-hospedado) BYOCDN para a Otimização na borda no Adobe Brand Visibility.</target>
</trans-unit>
<trans-unit id="tu3" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server</source>
<target xml:lang="en-XX">Servidor HTTP Apache</target>
</trans-unit>
<trans-unit id="tu4" xml:space="preserve">
<source xml:lang="en-US">This configuration applies when Apache HTTP Server acts as the reverse proxy in front of your origin (a self-hosted setup, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>without<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). It routes agentic traffic (requests from AI bots and LLM user agents) to the Edge Optimize backend service (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Human visitors and SEO bots continue to be served from your origin as usual. To test the configuration, after the setup is complete, look for the header <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> in the response.</source>
<target xml:lang="en-XX">Essa configuração se aplica quando o Servidor HTTP Apache atua como proxy reverso na frente da sua origem (uma configuração auto-hospedada, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>sem<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> o AEM Dispatcher). Ela roteia o tráfego agêntico (solicitações de bots de IA e agentes de usuário de LLM) para o serviço de back-end da Otimização na borda (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Visitantes humanos e bots de SEO continuam sendo atendidos a partir da sua origem normalmente. Para testar a configuração, após sua conclusão, procure o cabeçalho <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> na resposta.</target>
</trans-unit>
<trans-unit id="tu5" xml:space="preserve">
<source xml:lang="en-US">The integration is a set of native Apache <ph id="1" ctype="x-CODE">`Include`</ph> files — there is no code or worker to deploy. You download three files, set your API key, and add two <ph id="2" ctype="x-CODE">`Include`</ph> lines to your virtual host.</source>
<target xml:lang="en-XX">A integração é um conjunto de arquivos nativos do Apache <ph id="1" ctype="x-CODE">`Include`</ph> — não há código nem worker para ser implantado. Você baixa três arquivos, define sua chave de API e adiciona duas linhas <ph id="2" ctype="x-CODE">`Include`</ph> ao host virtual.</target>
</trans-unit>
<trans-unit id="tu6" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisites<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Pré-requisitos<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu7" xml:space="preserve">
<source xml:lang="en-US">Before you set up the Apache routing rules, ensure you have:</source>
<target xml:lang="en-XX">Antes de configurar as regras de roteamento do Apache, certifique-se de ter:</target>
</trans-unit>
<trans-unit id="tu8" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server 2.4 or later with these modules enabled: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph>, and <ph id="7" ctype="x-CODE">`setenvif`</ph>.</source>
<target xml:lang="en-XX">O servidor HTTP Apache 2.4 ou posterior com estes módulos habilitados: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph> e <ph id="7" ctype="x-CODE">`setenvif`</ph>.</target>
</trans-unit>
<trans-unit id="tu9" xml:space="preserve">
<source xml:lang="en-US">Access to your Apache configuration (the <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> for your site) and the ability to reload Apache.</source>
<target xml:lang="en-XX">Acesso à configuração do Apache (o <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> do site) e a capacidade de recarregar o Apache.</target>
</trans-unit>
<trans-unit id="tu10" xml:space="preserve">
<source xml:lang="en-US">An Edge Optimize API key retrieved from the Adobe Brand Visibility UI. For steps, see <ph id="1" ctype="x-LINK">[</ph>Retrieve your API keys<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</source>
<target xml:lang="en-XX">Uma chave de API da otimização na borda foi recuperada da interface do Adobe Brand Visibility. Para obter as etapas, consulte <ph id="1" ctype="x-LINK">[</ph>Recuperar suas chaves de API<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</target>
</trans-unit>
<trans-unit id="tu11" xml:space="preserve">
<source xml:lang="en-US">(Optional) To test staging routing, see <ph id="1" ctype="x-LINK">[</ph>Staging API key<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</source>
<target xml:lang="en-XX">(Opcional) Para testar o roteamento de preparo, consulte <ph id="1" ctype="x-LINK">[</ph>Chave de API de preparo<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</target>
</trans-unit>
<trans-unit id="tu12" xml:space="preserve">
<source xml:lang="en-US">Configuration</source>
<target xml:lang="en-XX">Configuração</target>
</trans-unit>
<trans-unit id="tu13" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Download the configuration files<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Baixar os arquivos de configuração<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu14" xml:space="preserve">
<source xml:lang="en-US">Download the three Edge Optimize include files from the <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimize at Edge code samples repository<ph id="2" ctype="x-LINK">[#$tu15]</ph> and place them in a directory on your Apache server (for example, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</source>
<target xml:lang="en-XX">Baixe os três arquivos de inclusão da Otimização na borda do <ph id="1" ctype="x-LINK">&lbrack;</ph>repositório de exemplos de código do Otimizar na borda<ph id="2" ctype="x-LINK">[#$tu15]</ph> e coloque-os em um diretório no seu servidor Apache (por exemplo, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</target>
</trans-unit>
<trans-unit id="tu16" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">File</source>
<target xml:lang="en-XX">Arquivo</target>
</trans-unit>
<trans-unit id="tu17" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Purpose</source>
<target xml:lang="en-XX">Propósito</target>
</trans-unit>
<trans-unit id="tu18" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></target>
</trans-unit>
<trans-unit id="tu19" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Detects AI bots, injects the Edge Optimize headers, routes HTML page requests to the backend, and sets up cache isolation and failover.</source>
<target xml:lang="en-XX">Detecta bots de IA, injeta os cabeçalhos de Otimização na borda, roteia solicitações de página HTML para o back-end e configura o isolamento e o failover do cache.</target>
</trans-unit>
<trans-unit id="tu20" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></target>
</trans-unit>
<trans-unit id="tu21" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Replays the original request against your origin if Edge Optimize returns an error.</source>
<target xml:lang="en-XX">Reenvia a solicitação original para sua origem se o Otimizar na borda retornar um erro.</target>
</trans-unit>
<trans-unit id="tu22" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`domains.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph></target>
</trans-unit>
<trans-unit id="tu23" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Enables Optimize at Edge per domain and holds your API key.</source>
<target xml:lang="en-XX">Habilita a Otimização na borda por domínio e armazena sua chave de API.</target>
</trans-unit>
<trans-unit id="tu24" xml:space="preserve">
<source xml:lang="en-US">You do not need to modify <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> or <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use them as-is.</source>
<target xml:lang="en-XX">Você não precisa modificar <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> ou <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use-os como estão.</target>
</trans-unit>
<trans-unit id="tu25" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Enable your domain and set the API key (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Habilite seu domínio e defina a chave de API (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu26" xml:space="preserve">
<source xml:lang="en-US">Edit <ph id="1" ctype="x-CODE">`domains.conf`</ph> and add one line per domain you are enabling. Replace the host with your domain and <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> with the key from the Adobe Brand Visibility UI. Domains not listed route to origin unchanged, so you can enable one domain at a time.</source>
<target xml:lang="en-XX">Edite <ph id="1" ctype="x-CODE">`domains.conf`</ph> e adicione uma linha por cada domínio que você está habilitando. Substitua o host pelo seu domínio e <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> pela chave da interface do Adobe Brand Visibility. Os domínios não listados são roteados para a origem sem alterações, portanto, você só pode habilitar um domínio por vez.</target>
</trans-unit>
<trans-unit id="tu27" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Include the files in your virtual host<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Incluir os arquivos no host virtual<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu28" xml:space="preserve">
<source xml:lang="en-US">Add the two <ph id="1" ctype="x-CODE">`Include`</ph> lines to your existing <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph>. The routing file goes <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>before<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> your rewrite and <ph id="5" ctype="x-CODE">`ProxyPass`</ph> rules; the failover file goes <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>after<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> them. In the example below, lines marked <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> are the only lines you add for Optimize at Edge — everything else (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph>, and the rest) is your existing, unchanged configuration.</source>
<target xml:lang="en-XX">Adicione as duas linhas <ph id="1" ctype="x-CODE">`Include`</ph> ao <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph> existente. O arquivo de roteamento vem <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>antes<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> das suas regras de reescrita e <ph id="5" ctype="x-CODE">`ProxyPass`</ph> regras; o arquivo de failover vai <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>depois<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> delas. No exemplo abaixo, as linhas marcadas com <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> são as únicas linhas que você adiciona para Otimizar na borda — todo o restante (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph> e o restante) faz parte da sua configuração existente, sem alterações.</target>
</trans-unit>
<trans-unit id="tu29" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Reload Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Recarregar Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu30" xml:space="preserve">
<source xml:lang="en-US">Validate the configuration and reload Apache to apply the changes.</source>
<target xml:lang="en-XX">Valide a configuração e recarregue o Apache para aplicar as alterações.</target>
</trans-unit>
<trans-unit id="tu31" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></target>
</trans-unit>
<trans-unit id="tu32" xml:space="preserve">
<source xml:lang="en-US">Bot-optimized and human responses are kept in separate cache entries automatically (the routing file sets <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). If your Apache already uses <ph id="2" ctype="x-CODE">`mod_cache`</ph>, ensure it has <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> so the cache lookup runs after the Edge Optimize headers are set.</source>
<target xml:lang="en-XX">As respostas otimizadas para bots e as respostas humanas são armazenadas automaticamente em entradas separadas do cache (o arquivo de roteamento define <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). Se o seu Apache já utiliza <ph id="2" ctype="x-CODE">`mod_cache`</ph>, certifique-se de que ele tenha <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> para que a consulta ao cache seja executada após a definição dos cabeçalhos de Otimização na borda.</target>
</trans-unit>
<trans-unit id="tu33" xml:space="preserve">
<source xml:lang="en-US">Allow Optimize at Edge through firewall rules (optional)</source>
<target xml:lang="en-XX">Permitir Otimização na borda por meio de regras de firewall (opcional)</target>
</trans-unit>
<trans-unit id="tu34" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></target>
</trans-unit>
<trans-unit id="tu35" xml:space="preserve">
<source xml:lang="en-US">Verify the setup</source>
<target xml:lang="en-XX">Verificar a configuração</target>
</trans-unit>
<trans-unit id="tu36" xml:space="preserve">
<source xml:lang="en-US">After completing the setup, verify that bot traffic is being routed to Edge Optimize and that human traffic remains unaffected.</source>
<target xml:lang="en-XX">Após concluir a configuração, verifique se o tráfego de bots está sendo roteado para o Edge Optimize e se o tráfego humano permanece inalterado.</target>
</trans-unit>
<trans-unit id="tu37" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test bot traffic (should be optimized)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Tráfego de bots de teste (deve ser otimizado)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu38" xml:space="preserve">
<source xml:lang="en-US">Simulate an AI bot request using an agentic user-agent:</source>
<target xml:lang="en-XX">Simular uma solicitação de bot de IA usando um agente de usuário agêntico:</target>
</trans-unit>
<trans-unit id="tu39" xml:space="preserve">
<source xml:lang="en-US">A successful response includes the <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header, confirming that the request was routed through Edge Optimize:</source>
<target xml:lang="en-XX">Uma resposta bem-sucedida inclui o cabeçalho <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>, confirmando que a solicitação foi roteada pelo Edge Otimize:</target>
</trans-unit>
<trans-unit id="tu40" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test human traffic (should NOT be affected)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Teste o tráfego humano (NÃO deve ser afetado)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu41" xml:space="preserve">
<source xml:lang="en-US">Simulate a regular human browser request:</source>
<target xml:lang="en-XX">Simule uma solicitação regular de navegador humano:</target>
</trans-unit>
<trans-unit id="tu42" xml:space="preserve">
<source xml:lang="en-US">The response should <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>not<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contain the <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header. The page content and response time should remain identical to before enabling Optimize at Edge.</source>
<target xml:lang="en-XX">A resposta <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>não<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> deve conter o cabeçalho <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>. O conteúdo da página e o tempo de resposta devem permanecer idênticos aos de antes da habilitação da otimização na borda.</target>
</trans-unit>
<trans-unit id="tu43" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. How to differentiate between the two scenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Como diferenciar entre os dois cenários<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu44" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Header</source>
<target xml:lang="en-XX">Cabeçalho</target>
</trans-unit>
<trans-unit id="tu45" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Bot traffic (optimized)</source>
<target xml:lang="en-XX">Tráfego de bots (otimizado)</target>
</trans-unit>
<trans-unit id="tu46" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Human traffic (unaffected)</source>
<target xml:lang="en-XX">Tráfego humano (não afetado)</target>
</trans-unit>
<trans-unit id="tu47" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></target>
</trans-unit>
<trans-unit id="tu48" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present — contains a unique request ID</source>
<target xml:lang="en-XX">Presente — contém uma ID de solicitação exclusiva</target>
</trans-unit>
<trans-unit id="tu49" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Ausente</target>
</trans-unit>
<trans-unit id="tu50" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></target>
</trans-unit>
<trans-unit id="tu51" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present only if failover occurred (value: <ph id="1" ctype="x-CODE">`1`</ph>)</source>
<target xml:lang="en-XX">Presente somente se houver um failover (valor: <ph id="1" ctype="x-CODE">`1`</ph>)</target>
</trans-unit>
<trans-unit id="tu52" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Ausente</target>
</trans-unit>
<trans-unit id="tu53" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></target>
</trans-unit>
<trans-unit id="tu54" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></target>
</trans-unit>
</body>
</file>
</xliff>