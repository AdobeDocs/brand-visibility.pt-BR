---
title: Oportunidades de otimização
description: Saiba como usar o painel de oportunidades para detectar automaticamente como seu site pode ser aprimorado para aumentar a visibilidade da marca.
feature: Opportunities
autotag-review: '2026-07-15T18:08:26.657Z'
TQID: 'https://experienceleague.adobe.com/nEVOXJiQZIqfs2Q-tpA3DeiBNwpZAjhMSyIVuNlACdM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
  - id: e0ec491f-fe51-42b6-801c-1c0dfcc0e64f
    internal-label: Technical GEO
  - id: fe92ae96-fc87-4fea-96a0-adc06310d4f4
    internal-label: Offsite
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a37190f4b75d5cedb2269669429357324bbbc08c
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 86%
---

# Oportunidades de otimização

As oportunidades de otimização são insights detectados automaticamente que mostram onde o site e a presença externa podem ser aprimorados para aumentar a visibilidade da marca em pesquisas com IA.

Essas otimizações incluem correções na página (adição de conteúdo estruturado, links canônicos ou resumos), ajustes técnicos (desbloqueio de rastreadores de IA ou resolução de erros) e influência no conteúdo de sites de terceiros com autoridade. Aproveitar essas oportunidades de otimização ajuda sua marca a ser representada com precisão e aumenta a probabilidade de ser citada em respostas generativas.

<!--![Optimization opportunities](/help/dashboards/assets/oport.png)-->

## Painel de oportunidades

As oportunidades de otimização apresentadas no painel são priorizadas com base nas lacunas em relação aos concorrentes, nos tópicos em alta e nos dados de desempenho, e apresentadas em forma de lista. Você pode procurar uma oportunidade específica usando o campo de pesquisa. Além disso, as oportunidades são agrupadas por tags e você pode clicar diretamente em uma tag para mostrar todas as oportunidades agrupadas sob ela.

Clique em **Detalhes** para abrir uma janela separada onde mais informações e orientações adicionais serão fornecidas.

## Oportunidades aceitas

Apresentamos abaixo uma tabela de oportunidades aceitas no momento:

| Oportunidade | Tipo | Problemas identificados | Sugestões de correção |
|---------|----------|----------|----------|
| [Adicionar resumos compatíveis com LLM](/help/dashboards/opportunities/add-llm-friendly-summaries.md) | Conteúdo (no local) | Identifica páginas com alto tráfego que não possuem resumos concisos e pontos-chave estruturados no nível da página ou da seção, o que dificulta que os agentes de IA analisem e interpretem as mensagens da marca. Mostra os URLs afetados e onde os resumos são recomendados. | Revise resumos e pontos principais gerados por IA, fundamentados no conteúdo existente, e implante-os na borda da CDN com a Otimização na borda para que os agentes recebam um contexto mais claro e fácil de analisar. |
| [Adicionar perguntas frequentes relevantes](/help/dashboards/opportunities/add-relevant-faqs.md) | Conteúdo (no local) | Identifica páginas com alto tráfego que não possuem conteúdo estruturado de perguntas e respostas alinhado ao seu conjunto de prompts, o que dificulta que os agentes de IA associem as perguntas dos usuários à sua página. Mostra os URLs afetados e onde as perguntas frequentes são recomendadas. | Revise o conteúdo de perguntas frequentes gerado por IA e alinhado à intenção, fundamentado no material existente da página, e implante-o na borda da CDN com a Otimização na borda para que os agentes recebam um contexto de perguntas e respostas mais claro. |
| [Adicionar resumos de transcrições de multimídia](/help/dashboards/opportunities/add-multimedia-transcript-summaries.md) | Conteúdo (no local) | Identifica páginas em que as informações principais são incorporadas em vídeo ou outras mídias sem transcrições ou resumos legíveis por máquina, tornando esse conteúdo difícil de ser usado pelos agentes de IA. Mostra URLs afetados e texto recomendado. | Revise os resumos de transcrição gerados por IA com base na mídia e página e implante na borda da CDN com a Otimização na borda para que os agentes recebam texto legível por máquina (por exemplo, próximo ao vídeo relevante). |
| [Tráfego bloqueado por robots.txt](/help/dashboards/opportunities/traffic-blocked-by-robots.md) | GEO técnico | Analisa o seu arquivo robots.txt em busca de regras que bloqueiam seletivamente agentes de IA de conteúdo que, de outra forma, seria publicamente acessível. Relata URLs afetados e agentes bloqueados. | Atualize o arquivo robots.txt para permitir o acesso de rastreadores de IA compatíveis, quando apropriado. |
| [Erros de tráfego agêntico](/help/dashboards/opportunities/agentic-traffic-errors.md) | GEO técnico | Monitora os logs da CDN em busca de respostas de erro 404, 403 e 5xx retornadas aos agentes de IA. Relata URLs afetados e o total de acessos perdidos. | Corrigir links corrompidos, atualizar permissões e resolver problemas do lado do servidor para que o conteúdo principal retorne 200 respostas. |
| [Simplificar conteúdos complexos](/help/dashboards/opportunities/simplify-complex-content.md) | Conteúdo (no local) | Identifica páginas com alto tráfego nas quais textos densos ou complexos ficam abaixo dos limites de legibilidade, dificultando a interpretação de informações essenciais por agentes de IA. Mostra os URLs afetados e onde o texto simplificado é recomendado. | Revise o texto aprimorado gerado por IA com base no conteúdo existente da página e, em seguida, implante-o na borda da CDN usando a Otimização na borda, para que os agentes recebam trechos mais claros e fáceis de ler. |
| [Recuperar visibilidade do conteúdo](/help/dashboards/opportunities/recover-content-visibility.md) | GEO técnico | Sinaliza páginas em que o conteúdo crítico está oculto de agentes de IA. Mostra os URLs afetados e o conteúdo esperado que pode ser recuperado. | Pré-renderize as páginas na camada da CDN usando Otimização na borda para disponibilizar mais conteúdo a agentes de IA sem execução de JavaScript. |
| [Adicionar Índice](/help/dashboards/opportunities/add-table-of-contents.md) | GEO técnico | Detecta páginas que não possuem uma organização estrutural clara ou títulos de navegação, o que dificulta que os agentes de IA analisem e mapeiem o conteúdo para as consultas dos usuários. Mostra os URLs afetados e onde um índice estruturado é recomendado. | Revise o sumário estruturado sugerido, com títulos vinculados por âncoras que refletem as principais seções da página, e implante-o na borda da CDN com a Otimização na borda para que um sumário seja inserido no HTML, melhorando a estrutura da página para que os modelos possam extrair, mapear e citar seções relevantes com mais facilidade. |
| [Análise da Wikipédia](/help/dashboards/opportunities/wikipedia-analysis.md) | Fora do local | Analisa a página da sua empresa na Wikipédia em comparação com os concorrentes do setor, considerando referências, seções, extensão do conteúdo, imagens e integridade da caixa de informações. Identifica lacunas específicas onde sua página fica abaixo dos padrões do setor. | Analise as recomendações estratégicas geradas por IA para melhorar sua presença na Wikipédia, incluindo a adição de referências, o enriquecimento da caixa de informações, a expansão de seções e a melhoria da qualidade dos artigos. |
| [Análise de Visibilidade e Reputação de citações no YouTube](/help/dashboards/opportunities/youtube-sentiment-analysis.md) | Canais externos, redes sociais e comunidade | Analisa vídeos do YouTube que os mecanismos de IA citam para o conjunto de prompts da sua Presença da marca. Esta oportunidade mede como sua marca é mencionada, retratada e comparada com outras marcas no mercado em termos de menções de marca, sentimento, participação de voz e tópicos recorrentes. Aparece somente quando os vídeos do YouTube são detectados como citações. | Revise as recomendações priorizadas para fortalecer como sua marca é exibida nos vídeos que a IA cita, com ações sugeridas e as equipes responsáveis. |
| [Análise de Visibilidade e Reputação de citações no Reddit](/help/dashboards/opportunities/reddit-sentiment-analysis.md) | Canais externos, redes sociais e comunidade | Analisa as threads do Reddit que os mecanismos de IA citam para o conjunto de prompts da sua Presença da marca. Esta oportunidade mede como sua marca é mencionada, retratada e comparada com outras marcas no mercado em termos de menções de marca, sentimento, participação de voz e tópicos recorrentes. Aparece somente quando as threads do Reddit são detectadas como citações. | Revise as recomendações priorizadas para fortalecer como sua marca aparece nas threads que a IA cita, com ações sugeridas e as equipes responsáveis. |
| [Análise de visibilidade e reputação do LinkedIn citada](/help/dashboards/opportunities/linkedin-sentiment-analysis.md) | Canais externos, redes sociais e comunidade | Analisa publicações e artigos do LinkedIn que os mecanismos de IA citam para o conjunto de prompts da sua Presença da marca. Esta oportunidade mede como sua marca é mencionada, retratada e comparada com outras marcas no mercado em termos de menções de marca, sentimento, participação de voz e tópicos recorrentes. Aparece somente quando publicações ou artigos do LinkedIn são detectados como citações. | Revise as recomendações priorizadas para fortalecer como sua marca aparece nas publicações citadas pela IA, com ações sugeridas e as equipes responsáveis. |
| [Análise de Visibilidade e Reputação de citações de fontes da Web](/help/dashboards/opportunities/cited-sentiment-analysis.md) | Canais externos, redes sociais e comunidade | Analisa as páginas da Web que os mecanismos de IA mais citam para o conjunto de prompts de Presença da marca. Verifica se essas páginas representam sua marca de forma completa e favorável e onde você pode corrigir, fortalecer ou ganhar citações. Revisa menções de marca, participação de voz e temas recorrentes nas páginas citadas de maior autoridade. | Revise as recomendações priorizadas para fortalecer como sua marca aparece nas páginas que a IA cita, com ações sugeridas e as equipes responsáveis. |
| [Enriquecer Catálogo de Produtos](/help/dashboards/opportunities/enrich-product-catalog.md) | Conteúdo (no local), Adobe Commerce | Identifica os produtos do catálogo do Commerce cujos nomes ou descrições são muito genéricos, tecnicamente densos ou ambíguos para serem interpretados pelos LLMs. Mostra PDPs avaliados, contexto de tráfego agêntico e enriquecimentos narrativos gerados por IA. | Revise e edite os nomes e as descrições de produtos propostos e implante otimizações para publicar atualizações diretamente no catálogo do Adobe Commerce (com reversão de Sugestões corrigidas). |
| [Enriquecer páginas de detalhes do produto](/help/dashboards/opportunities/enrich-product-detail-pages.md) | GEO técnica, Adobe Commerce | Para as vitrines do Adobe Commerce, compara os dados completos do catálogo ao que os agentes de IA podem acessar em cada página de detalhes do produto; mostra PDPs em que as variantes, as especificações, os atributos e os campos de catálogo relacionados estão ausentes no HTML visível para agentes, priorizados pelo tráfego agêntico. | Destaca informações recuperáveis do catálogo que estão ausentes na visualização dos agentes e explica por que elas são importantes para a descoberta de produtos orientada por LLMs; implante com o Otimizar na borda para disponibilizar um instantâneo do HTML totalmente pré-renderizado e compatível com IA para o tráfego agêntico na borda da CDN, permitindo que os agentes recebam um contexto avançado de produtos do seu catálogo sem alterações no CMS ou no catálogo. |
| [Marcas H1 e Meta](/help/dashboards/opportunities/h1-meta-tags.md) | Conteúdo (no local) | Identifica as páginas com mais espaço para aprimoramento relacionado ao cabeçalho H1. Ele verifica vários aspectos, como: título da página, metadescrição, tags ausentes, tags muito longas ou muito curtas, falta de uma palavra-chave primária ou páginas que incluem vários H1s. Mostra URLs afetados, classificações atuais e tráfego de agente. | Revise e edite as substituições de H1, título e metadescrição geradas pela IA e implante-as na origem no AEM as a Cloud Service ou Edge Delivery Services. |
| [Atualização do conteúdo](/help/dashboards/opportunities/content-freshness.md) | Conteúdo (no local) | Identifica postagens desatualizadas em blogs informativos cuja última atualização real foi há mais de 90 dias, o que pode reduzir suas classificações de pesquisa e a frequência com que os mecanismos de resposta da IA as citam. Mostra URLs, palavras-chave primárias e classificações atuais afetadas. | Revise e edite as atualizações geradas pela IA do parágrafo de abertura, incluindo a palavra-chave primária e um link de produto relevante, e depois implante-as na origem no AEM as a Cloud Service. |

## Espaço de trabalho Oportunidade

Quando você decide agir sobre uma oportunidade,
[o Espaço de trabalho de oportunidades](/help/dashboards/opportunities/opportunity-workspace.md) é onde você planeja, executa e monitora a iniciativa de otimização resultante. Ele agrupa oportunidades relacionadas para que você possa atribuir a propriedade, monitorar o progresso e medir os resultados com o Mecanismo de medição de impacto.

## Otimização automática {#auto-optimization}

A otimização automática permite a implantação de otimizações recomendadas com um só clique, reduzindo as tarefas manuais e o tempo necessário para obter resultados. As otimizações podem ser aplicadas na fonte de conteúdo ou na borda da CDN. A otimização automática na borda está disponível atualmente em acesso antecipado para algumas oportunidades. Para obter mais detalhes, consulte a página do recurso [Otimização na borda](/help/dashboards/optimize-at-edge/overview.md).

<!--
### Recover Content Visibility Opportunity {#recover-contet}

As stated above, the content visibility opportunity, flags pages where key content is lost for AI agents due to client-side rendering. For each identified page, it shows you exactly which content is missing from the AI agent view, helping you pinpoint visibility gaps. It's also supported by an edge-based pre-rendering capability that can serve more HTML content to agentic traffic without requiring Content Management System (CMS) changes. This functionality is currently in Early Access and requires setup from the Adobe Brand Visibility team. Please contact `llmo-at-edge@adobe.com` to activate the content visibility opportunity.
-->

### Ferramentas adicionais

O verificador de visibilidade em [LLM](https://chromewebstore.google.com/detail/is-your-webpage-citable/jbjngahjjdgonbeinjlepfamjdmdcbcc)
é uma extensão do Chrome que permite ver exatamente quanto do conteúdo da sua página os LLMs conseguem acessar e também o que permanece oculto. Projetado como uma ferramenta de diagnóstico independente e gratuita, ele não exige licença ou configuração do produto. Com um único clique, os usuários podem avaliar a legibilidade por máquina de qualquer site e visualizar uma comparação lado a lado do que os agentes de IA veem em relação ao que os usuários humanos veem. Além disso, ele estima quanto conteúdo é possível recuperar usando o Adobe Brand Visibility.

<!--
| Detect Missing Hreflang | Content (Onsite)| Flags pages missing hreflang attributes. Provides affected URLs and expected coverage by language/region.| Implement hreflang tags to indicate correct localized versions. |
| Detect Missing Canonicals | Content (Onsite) | Scans for pages without canonical tags or with conflicting tags. Lists affected URLs and duplicates. | Add canonical tags pointing to the preferred version of each page. Ensure consistent usage across variants. |
-->
