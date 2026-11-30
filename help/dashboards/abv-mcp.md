---
title: ADOBE BRAND VISIBILITY MCP
description: Saiba como usar o Servidor do Adobe Brand Visibility (ABV) Model Context Protocol (MCP) para acessar insights do ABV a partir do Ask ABV, do CX Enterprise Coworker e dos assistentes de IA externos.
source-git-commit: 8b191237e7f5be9160457e59c2b612ed98b861f0
workflow-type: tm+mt
source-wordcount: '2226'
ht-degree: 2%
---

# ADOBE BRAND VISIBILITY MCP {#abv-mcp}

O Servidor do protocolo de contexto de modelo (MCP) da Adobe Brand Visibility (ABV) traz a inteligência e os recursos do Adobe Brand Visibility diretamente para seu assistente de IA preferido.

Usando a linguagem natural, você pode:

* Entenda como sua marca aparece nas respostas geradas por IA.
* Analisar o desempenho competitivo e identificar oportunidades de mercado.
* Entenda como as plataformas de IA representam sua marca e quais fontes influenciam as respostas geradas pela IA.
* Crie e refine sua estratégia de monitoramento imediato.
* Identifique oportunidades para melhorar a visibilidade da IA e implante otimizações compatíveis.
* Entenda como os bots e agentes de IA acessam seu site e como as plataformas de IA direcionam o tráfego de referência.
* Faça upload de documentos, PDFs e imagens para fornecer contexto adicional para suas perguntas e combinar suas próprias informações com os insights do Adobe Brand Visibility.

As respostas usam os dados do Adobe Brand Visibility e, quando aplicável, incluem links para exibições relevantes no produto, para que você possa validar as conclusões e continuar a análise.

>[!NOTE]
>
>O Adobe Brand Visibility MCP está disponível somente para clientes ABV pagantes.

## Acesso ao Adobe Brand Visibility por meio de experiências conversacionais {#conversational-experiences}

Você pode interagir com o Adobe Brand Visibility usando a linguagem natural em várias experiências de conversação.

### Pergunte ao ABV {#ask-abv}

Pergunte à ABV se é a experiência de conversação nativa no Adobe Brand Visibility.

Você pode fazer perguntas sobre a visibilidade de IA da sua marca, investigar tendências de desempenho, explorar insights competitivos e identificar oportunidades para melhorar a visibilidade de IA da sua marca sem precisar navegar pelos painéis individuais.

Pergunte à ABV também para carregar documentos, PDFs e imagens, para que você possa trazer seu próprio contexto comercial para a conversa e combiná-lo com a inteligência do Adobe Brand Visibility.

**Introdução**

1. Faça logon no Adobe Brand Visibility em [https://abv.adobe.com](https://abv.adobe.com).
1. Abra **Pergunte à ABV**.
1. Faça uma pergunta sobre a visibilidade da IA da sua marca.
1. Ou, opcionalmente, faça upload de um documento, PDF ou imagem para fornecer contexto adicional para a sua pergunta.
1. Faça perguntas de acompanhamento para explorar insights e refinar sua análise.

Por exemplo:

*Como a participação de voz da minha marca mudou nas últimas quatro semanas e quais concorrentes ganharam visibilidade?*

![Pergunte à ABV sobre como mostrar participação de voz e visibilidade da marca por marca](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### Trabalhe com seus próprios documentos e imagens {#work-with-your-own-documents-and-images}

Faça upload dos arquivos diretamente em uma conversa Pergunte à ABV para fornecer contexto adicional às suas perguntas.

Por exemplo, você pode carregar:

* Estratégias de marketing e resumos de campanha.
* Prioridades de negócios e planos de lançamento de produtos.
* Diretrizes da marca e informações sobre o produto.
* Relatórios de desempenho e pesquisa competitiva.
* Capturas de tela de respostas geradas pela IA ou outras informações relevantes.

Pergunte à ABV se ela pode usar as informações nos arquivos carregados junto com os dados do Adobe Brand Visibility para ajudar você a investigar perguntas comerciais e identificar oportunidades relevantes.

### CX Enterprise Coworker {#cx-enterprise-coworker}

O Adobe Brand Visibility se integra nativamente ao CX Enterprise Coworker para que você possa acessar os insights e as ações compatíveis do Adobe Brand Visibility diretamente na experiência do Colaborador.

Você também pode usar a inteligência do Adobe Brand Visibility juntamente com outros recursos de produto conectados do Adobe para oferecer suporte a fluxos de trabalho entre produtos.

O Adobe Brand Visibility MCP Server é integrado ao Gateway do Colaborador, e os manifestos padrão do Colaborador o incluem. Se a sua organização estiver ativada e utilizar a configuração padrão, não será necessário registrar, conectar ou configurar manualmente o servidor ABV MCP.

**Introdução**

1. Abra o CX Enterprise Coworker.
1. Iniciar uma conversa.
1. Faça uma pergunta sobre a visibilidade da IA da sua marca.

Por exemplo:

*Usando o Adobe Brand Visibility, forneça-me um resumo executivo do desempenho de Presença da marca da minha marca nas últimas quatro semanas.*

![Conversação do CX Enterprise Coworker mostrando um resumo da Presença da marca do Adobe Brand Visibility](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>Seus direitos de produto e permissões de usuário existentes controlam o acesso aos recursos do Adobe Brand Visibility.

### Assistentes de IA externos {#external-ai-assistants}

Você pode conectar o Adobe Brand Visibility aos assistentes de IA externos compatíveis por meio do servidor MCP do Adobe Brand Visibility.

Isso permite que você acesse os insights e as ações compatíveis do Adobe Brand Visibility no assistente de IA de sua preferência e combine a inteligência do Adobe Brand Visibility com outros aplicativos e fontes de dados conectados.

Para implantações de assistentes de IA corporativa, um administrador pode precisar configurar o conector centralmente antes que usuários individuais possam se conectar usando suas contas do Adobe.

#### Assistentes compatíveis de IA {#compatible-ai-assistants}

Você pode conectar o Adobe Brand Visibility MCP Server aos seguintes aplicativos:

* Claude Antrópico
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Microsoft 365 Copilot
* GitHub Copilot
* código Claude
* Cursor
* OpenAI Codex
* CLI do Gemini

Outros assistentes de IA que oferecem suporte a servidores MCP remotos por HTTP transmissível com autenticação OAuth também podem ser compatíveis.

Os assistentes de IA externos exigem uma conexão inicial e uma configuração de autenticação. Os recursos compatíveis podem variar dependendo do assistente de IA, do plano de assinatura e da configuração do administrador.

## Escolha de uma experiência de conversação {#choosing-a-conversational-experience}

| | Pergunte ao ABV | CX Enterprise Coworker | Assistentes de IA externos |
|---|---|---|---|
| **Onde você acessa** | No Adobe Brand Visibility | No CX Enterprise Coworker | No assistente de IA de sua preferência |
| **Benefício principal** | Análise de conversa dentro da ABV | Fluxos de trabalho entre produtos do Adobe | Inteligência ABV em seus fluxos de trabalho existentes |
| **Configuração necessária** | Nenhum | Nenhum para organizações habilitadas que usam configurações padrão | Conexão e autenticação MCP iniciais |
| **Permissões de acesso** | Permissões ABV existentes | Permissões ABV existentes | Permissões ABV existentes e controles específicos do cliente |

## Conectar seu assistente de IA {#connect-your-ai-assistant}

Esta seção descreve como conectar assistentes de IA externos ao servidor MCP do Adobe Brand Visibility.

Se você usar Ask ABV ou CX Enterprise Coworker com a configuração padrão, não será necessário seguir estas instruções de conexão.

### Antes de começar {#before-you-begin}

Para usar o Adobe Brand Visibility MCP Server, é necessário:

* Acesso ao Adobe Brand Visibility ([https://abv.adobe.com](https://abv.adobe.com)) por meio de sua conta da Adobe.
* Acesso a um assistente de IA compatível.
* Permissão para configurar conectores personalizados, quando aplicável.

O servidor MCP fornece acesso apenas a organizações e marcas que você já está autorizado a acessar no Adobe Brand Visibility.

Em espaços de trabalho de negócios e corporativos, um administrador pode precisar adicionar o conector uma vez para a organização. Cada usuário se conecta usando sua própria conta da Adobe.

**Detalhes da conexão**

| Configuração | Detalhes |
|---|---|
| URL do servidor | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| Nome da conexão | Adobe Brand Visibility |
| Tipo de conexão | Servidor MCP remoto |
| Transporte | HTTP transmitido |
| Autenticação | OAuth 2.0 |
| Fazer logon | Conta existente do Adobe |

O Adobe hospeda o servidor e o torna acessível pela Internet pública. Não é necessário configurar um firewall, VPN ou incluo na lista de permissões IP.

O servidor oferece suporte ao registro automático de cliente OAuth. A maioria dos assistentes de IA não exige a configuração de uma ID do cliente, segredo do cliente ou chave de API.

Determinados clientes, como os conectores federados do Microsoft 365 Copilot, exigem configuração OAuth adicional.

>[!NOTE]
>
>As instruções de conexão a seguir refletem a documentação de cada provedor a partir de outubro de 2026. Os nomes de menu, os requisitos de assinatura e a funcionalidade compatível podem mudar.

### Claude Antrópico {#anthropic-claude}

Planos compatíveis: Gratuito, Pro, Máximo, Equipe e Empresa. Os planos gratuitos são limitados a apenas um conector personalizado.

Depois de configurar o conector, você pode usá-lo nos [claude.ai](http://claude.ai), Claude Desktop, Cowork e nos aplicativos móveis Claude. Não é possível adicionar novos conectores de dispositivos móveis.

#### Planos individuais — gratuitos, profissionais e máximos {#claude-individual-plans}

1. Navegue até **Personalizar** > **Conectores**.
1. Selecione **+ Adicionar**, em seguida **Adicionar conector personalizado**.
1. Digite `Adobe Brand Visibility` como o nome do conector.
1. Insira a URL do Adobe Brand Visibility MCP Server e selecione **Continuar**.
1. Revise as configurações de autenticação detectadas automaticamente.
1. Selecione **Continuar** e depois **Adicionar**.
1. Selecione **Conectar** ao lado do Adobe Brand Visibility.
1. Faça logon usando sua conta da Adobe.

#### Planos de Equipe e Empresa {#claude-team-and-enterprise-plans}

Um proprietário ou administrador autorizado da organização deve primeiro adicionar o conector.

**Configuração do administrador**

1. Navegue até **Configurações da organização** > **Conectores**.
1. Selecione **Adicionar** > **Personalizado** > **Web**.
1. Digite `Adobe Brand Visibility` como o nome do conector.
1. Insira o URL do servidor do Adobe Brand Visibility MCP.
1. Revise as configurações de autenticação detectadas.
1. Em **Autenticação**, selecione **Entrar quando necessário** (recomendado) ou **Entrar agora**.
1. Deixe **Cabeçalhos de solicitação** vazios.
1. Selecione **Adicionar**.

**Configuração de usuário individual**

1. Navegue até **Personalizar** > **Conectores**.
1. Localize o Adobe Brand Visibility.
1. Selecione **Conectar**.
1. Faça logon usando sua conta da Adobe.

**Usando ABV em uma conversa**

Selecione o botão **+** na entrada do chat, abra **Conectores** e habilite o Adobe Brand Visibility.

### OpenAI ChatGPT {#openai-chatgpt}

Planos compatíveis: Plus, Pro, Business, Enterprise e Edu, de acordo com o guia de configuração de outubro de 2026.

Superfície suportada: ChatGPT na Web.

As ações compatíveis variam de acordo com o plano de assinatura. Os planos pessoais podem oferecer suporte somente a operações de leitura e busca, enquanto os departamentos de Negócios, Empreendimentos e Edu oferecem suporte a ações adicionais que dependem da configuração do administrador.

#### Planos pessoais — Plus e Pro {#chatgpt-personal-plans}

1. Navegue até **Configurações** > **Aplicativos** > **Configurações avançadas**.
1. Habilitar **Modo de desenvolvedor**.
1. Retorne a **Configurações** > **Aplicativos** e selecione **Criar**.
1. Insira a seguinte configuração:
   * Nome: `Adobe Brand Visibility`
   * Descrição: `Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * URL do Servidor MCP: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * Autenticação: **OAuth**
1. Confirme se você confia na conexão.
1. Selecione **Criar**.
1. Faça logon usando sua conta da Adobe.

#### Espaços de trabalho de negócios {#chatgpt-business-workspaces}

Um administrador ou proprietário autorizado do espaço de trabalho deve criar e publicar a conexão.

1. Navegue até **Configurações do Workspace** > **Aplicativos** > **Criar**.
1. Habilite o **Modo de desenvolvedor** quando solicitado.
1. Insira o nome do conector, a descrição, o URL do servidor e a autenticação OAuth.
1. Selecione **Ferramentas de Verificação**.
1. Autentique usando sua conta da Adobe.
1. Selecione **Criar**.
1. Testar o rascunho de conexão em uma nova conversa.
1. Navegue até **Configurações do Workspace** > **Aplicativos** > **Rascunhos** e selecione **Publicar**.

Os membros do Workspace podem localizar o Adobe Brand Visibility nas configurações de Aplicativos e se conectar usando suas contas individuais do Adobe.

#### Workspaces Enterprise e Edu {#chatgpt-enterprise-and-edu-workspaces}

1. Um administrador habilita o **Modo de desenvolvedor** em **Configurações do Workspace** > **Permissões e funções** > **Dados Conectados**.
1. Os usuários autorizados habilitam o **Modo de desenvolvedor** em suas configurações pessoais.
1. Crie a conexão usando a mesma configuração que os espaços de trabalho de negócios.
1. Um administrador publica a conexão de **Configurações do Workspace** > **Aplicativos** > **Rascunhos**.
1. Configure as ações permitidas e o acesso do usuário, conforme apropriado.

>[!NOTE]
>
>Quando novos recursos do Adobe Brand Visibility MCP forem disponibilizados, talvez os **administradores** precisem atualizar a conexão publicada em **Configurações do Workspace** > **Aplicativos** > **Controle de ação** > **Atualizar**. As ações recém-descobertas podem exigir ativação explícita.

**Usando o Adobe Brand Visibility em uma conversa**

Inicie uma nova conversa e selecione Adobe Brand Visibility no menu Ferramentas ou mencione Adobe Brand Visibility diretamente em sua mensagem.

Para perguntas de acompanhamento que exigem dados ABV adicionais, selecione ou mencione o conector novamente, quando necessário.

### Microsoft Copilot Studio {#microsoft-copilot-studio}

O Microsoft Copilot Studio permite criar agentes personalizados que usam dados do Adobe Brand Visibility e ações compatíveis. Você pode publicar esses agentes em canais como Microsoft Teams e Microsoft 365 Copilot.

**Pré-requisitos**

* Acesso ao Microsoft Copilot Studio.
* Permissão para editar um agente.
* Políticas de dados da Plataforma de Energia que permitem a conexão.

**Instalação**

1. Abra o agente e navegue até **Ferramentas**.
1. Selecione **Adicionar uma ferramenta** > **Nova ferramenta** > **Protocolo de Contexto de Modelo**.
1. Insira o seguinte:
   * Nome do servidor: `Adobe Brand Visibility`
   * Descrição do servidor: `Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * URL do Servidor: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. Selecione **OAuth 2.0** como o método de autenticação.
1. Selecione **Descoberta dinâmica**.
1. Selecione **Criar** e **Avançar**.
1. Selecione **Criar uma nova conexão**.
1. Faça logon usando sua conta da Adobe.
1. Selecione **Adicionar ao agente**.
1. Teste o agente e publique-o nos canais selecionados.

Os administradores podem desativar recursos que modificam dados se um agente somente leitura for necessário.

### Microsoft 365 Copilot {#microsoft-365-copilot}

Os administradores do Microsoft 365 podem disponibilizar o Adobe Brand Visibility por meio de um conector federado personalizado. Os conectores federados foram projetados para acesso somente leitura. Se você precisar de ações de gravação, considere o Microsoft Copilot Studio.

**Pré-requisitos**

* Permissões de Administrador global ou Administrador de IA.
* Licenças do Microsoft 365 Copilot.
* Acesso ao Portal do Desenvolvedor de Equipes.
* Detalhes de configuração do OAuth do Adobe.

>[!NOTE]
>
>Entre em contato com o engenheiro de sucesso do cliente da Adobe antes de configurar essa conexão.

**Instalação**

1. Abra o Portal do Desenvolvedor do Teams.
1. Navegue até **Ferramentas** > **Registro do Cliente OAuth** > **Nova conexão OAuth**.
1. Insira a configuração OAuth fornecida pelo Adobe.
1. Salve a configuração e copie a ID de registro do cliente OAuth.
1. No centro de administração do Microsoft 365, navegue até **Copilot** > **Conectores** > **Galeria**.
1. Selecione **Criar um novo conector**.
1. Selecione **Conectar ao servidor MCP**.
1. Digite `Adobe Brand Visibility` como nome para exibição e a URL do servidor ABV MCP como a URL base.
1. Insira a ID de registro do OAuth e salve.
1. Use a **Implantação em etapas** para testar a conexão antes de implantá-la para todos os usuários.

### GitHub Copilot no Visual Studio Code {#github-copilot-vscode}

**Pré-requisitos:** uma versão recente do Visual Studio Code com o GitHub Copilot autenticado.

1. Abra a Paleta de comandos.
1. Execute **MCP: Adicionar Servidor**.
1. Selecione **HTTP**.
1. Insira o URL do servidor ABV MCP.
1. Digite `adobe-brand-visibility` como o nome do servidor.
1. Selecione a configuração **Global** ou **Workspace**.
1. Confie no servidor e inicie-o quando solicitado.
1. Faça logon usando sua conta da Adobe.
1. Abra o Copilot Chat no modo Agente e verifique se o Adobe Brand Visibility aparece na lista de ferramentas.

Como alternativa, adicione a seguinte configuração ao arquivo `.vscode/mcp.json` do seu espaço de trabalho:

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Aplicativo GitHub Copilot {#github-copilot-app}

1. Navegue até **Personalizar** > **MCP** > **Adicionar servidor personalizado**.
1. Selecione **HTTPS**.
1. Digite `Adobe Brand Visibility` como título.
1. Insira o URL do servidor do Adobe Brand Visibility MCP.
1. Selecione **Salvar**.
1. Faça logon usando sua conta da Adobe quando solicitado.

Para usar o conector em uma conversa, digite `/` e selecione **Adobe Brand Visibility**.

### código Claude {#claude-code}

Execute o seguinte comando no terminal:

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Adicione `--scope user` para disponibilizar a conexão em todos os projetos.

Inicie o Código Claude, digite `/mcp`, selecione `adobe-brand-visibility` e escolha **Autenticar** para entrar usando sua conta da Adobe.

### Cursor {#cursor}

Navegue até **Configurações do Cursor** > **MCP** > **Adicionar novo servidor MCP**.

Como alternativa, adicione a seguinte configuração a `~/.cursor/mcp.json` para todos os projetos ou `.cursor/mcp.json` para um projeto específico:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

Selecione **Conectar** ou **Precisa de logon** ao lado do servidor e autentique usando sua conta da Adobe.

### OpenAI Codex {#openai-codex}

Execute os seguintes comandos:

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

Como alternativa, no aplicativo de desktop Codex, navegue até **Configurações** > **Servidores MCP** > **Adicionar servidor**, selecione **HTTP de Streaming** e insira a URL do Servidor MCP ABV.

### CLI do Gemini {#gemini-cli}

Execute o seguinte comando:

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Inicie o Gemini CLI e execute:

```
/mcp auth adobe-brand-visibility
```

Autentique usando sua conta do Adobe e use o `/mcp` para verificar a conexão.

Como alternativa, configure o servidor em `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Outros assistentes de IA compatíveis com MCP {#other-mcp-compatible-ai-assistants}

Para conectar:

1. Localize a opção para adicionar um servidor ou ferramenta MCP de conector personalizado.
1. Insira o URL do servidor do Adobe Brand Visibility MCP.
1. Selecione a autenticação OAuth ou use as configurações detectadas automaticamente.
1. Faça logon usando sua conta da Adobe.

Os assistentes de IA que suportam apenas servidores MCP instalados localmente não podem se conectar diretamente ao servidor MCP do Adobe Brand Visibility.

### Verifique sua conexão {#verify-your-connection}

Depois de conectar o Adobe Brand Visibility ao seu assistente de IA, inicie uma conversa com o conector ativado e pergunte:

*Usando o Adobe Brand Visibility, a quais organizações e marcas eu tenho acesso?*

O assistente deve retornar as organizações e marcas que você está autorizado a acessar.
