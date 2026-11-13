---
title: Conteúdo atualizado
description: Saiba como o Adobe Brand Visibility identifica postagens desatualizadas de blogs informativos e ajuda a revisar e implantar parágrafos de abertura atualizados.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a21d531c6f1d460368819b3f6610006208b0fbea
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---

# Conteúdo atualizado

Os mecanismos de pesquisa e os mecanismos de resposta de IA favorecem o conteúdo atual. Quando uma postagem de blog informativa dura meses sem ser atualizada, ela pode escorregar nas classificações de pesquisa, ser citada com menos frequência em respostas geradas por IA e enviar menos tráfegos de referência para o seu site. Atualização de conteúdo encontra suas publicações desatualizadas de blog informativo e fornece a cada uma delas uma atualização com melhorias GEO, por exemplo, incluindo a palavra-chave target e um link de produto relevante, sem alterar o significado da publicação. Ele é compatível com SEO (classificação na pesquisa tradicional) e GEO (otimização gerativa de mecanismo: ser citado por mecanismos de resposta de IA).

## Requisitos para usar a frescura do conteúdo

A Atualização de conteúdo está disponível atualmente para clientes que atendem a **todos os três** dos seguintes requisitos:

- **Tamanho do site:** seu site tem menos de 10.000 páginas.
- **Tipo de negócio:** você opera uma empresa que não é de comércio eletrônico.
- **Conteúdo do blog:** seu site inclui um blog.

Esses requisitos determinam a qualificação para a atualização do conteúdo. Em um site elegível, as sugestões se concentram nas páginas de blog informativas, conforme descrito abaixo.

>[!NOTE]
>
>A implantação está disponível somente para sugestões qualificadas em sites configurados para implantação do Adobe Experience Manager as a Cloud Service. Você deve ter as permissões necessárias para atualizar o conteúdo afetado.

## Quais páginas são o foco principal

O Adobe Brand Visibility classifica as páginas do site por intenção de pesquisa, de modo que o esforço vai para onde tem mais impacto. A novidade de conteúdo foca em páginas informativas de blogs: publicações escritas para responder a uma pergunta ou explicar um tópico. Essas são as páginas que as pessoas e os mecanismos de resposta de IA procuram para obter informações, portanto, mantê-las atualizadas é importante para a visibilidade. Páginas de produto, páginas de aterrissagem e páginas de utilitários, como listas de autor e categoria, não estão incluídas.

## Como uma página desatualizada é selecionada para otimização?

1. **Localizar a última atualização real.** O Adobe Brand Visibility lê vários sinais de &quot;última atualização&quot; que seu site publica para determinar a data mais confiável:
   - Datas na própria página: dados estruturados (schema.org dateModified), metatags e datas &quot;Atualizado em&quot; visíveis no corpo da publicação. Datas em barras laterais, listas de postagens relacionadas e rodapés são ignoradas.
   - A data da última modificação relatada pelo servidor Web.
   - A data lastmod no mapa de site XML.

   O Adobe Brand Visibility usa a fonte mais confiável disponível. Se essa fonte mostrar mais de uma data, a mais antiga será usada, de modo que um pequeno ajuste em outro lugar da página não ocultará o conteúdo desatualizado. Se uma página exibir somente sua data de publicação original, essa data será usada.
2. **Ignorar republicações em todo o site.** Quando a maioria do site parece ter sido atualizada de uma só vez (pelo menos 70% das páginas no mapa do site na mesma janela de 30 dias), isso geralmente significa uma republicação ou migração do CMS em vez de atualizações de conteúdo reais. Nesse caso, as datas do servidor e do mapa do site são reservadas, de modo que uma republicação em massa não pode fazer com que páginas desatualizadas pareçam novas.
3. **Sinalizar páginas desatualizadas.** Uma página é considerada desatualizada quando sua última atualização real tem mais de 90 dias. Páginas sem data não são sinalizadas, a menos que uma republicação em todo o site apague suas datas. Essas páginas ainda estão sinalizadas para serem revisadas.
4. **Escolha o que atualizar.** O Adobe Brand Visibility atualiza o parágrafo de abertura da publicação, que define o contexto para leitores, mecanismos de pesquisa e mecanismos de resposta de IA.

## O que molda cada atualização

- **Palavra-chave primária:** o Adobe Brand Visibility agrupa suas páginas em clusters de tópicos com base nas pesquisas fornecidas. O cluster ao qual uma publicação pertence fornece sua palavra-chave primária, de modo que a atualização reforça o tópico para o qual a página já é relevante. Os nomes de marca (sua marca ou de seu concorrente) e os termos de baixa qualidade são filtrados. Se uma publicação não pertencer a um cluster de tópicos, ela será ignorada em vez de receber uma palavra-chave adivinhada.
- **Tentativa de pesquisa:** nas páginas de conversão, como produtos e páginas de aterrissagem, um parágrafo de abertura atualizado não é o que move a agulha, portanto, essas páginas não são atualizadas. A novidade de conteúdo se concentra em páginas de blog informativas. Lá, o conteúdo atual corresponde ao que os pesquisadores e os mecanismos de resposta de IA esperam e o link do produto adicionado orienta os leitores sobre as páginas que convertem.
- **Link interno do produto:** O Adobe Brand Visibility adiciona um link do parágrafo atualizado a uma de suas páginas de produto ou serviço relevantes, conectando conteúdo informativo às páginas que convertem. Ele escolhe o link com base no ajuste do tópico primeiro, depois no valor comercial e na demanda de pesquisa e, em seguida, na naturalidade com que o link é exibido na sentença. Se o parágrafo já vincular a uma página de produto adequada, esse link será mantido. Cada link é rotulado como relevante ou precisa ser revisado.

## O que é entregue

Um parágrafo de abertura atualizado que mantém suas frases, voz, comprimento, fatos e links existentes e adiciona apenas a palavra-chave primária e o link do produto. As diretrizes da marca são seguidas quando elas são fornecidas e o idioma que você já usa nunca é tratado como um problema.

Cada atualização é revisada automaticamente antes de você visualizá-la. Ele deve ser seguro, consistente com os fatos no original, sobre o tópico e manter todos os seus links originais. Ele também é pontuado no uso de palavras-chave, qualidade de escrita, fidelidade ao original e ajuste de link. Uma atualização que ficar aquém do necessário recebe mais uma tentativa. Cada sugestão mostra:

- Uma camada de qualidade: **Autofix-ready** (pronta para implantar como está) ou **Precisa de revisão** (vale a pena conferir antes de implantar). Atualizações que não atendem à barra de qualidade nunca são mostradas. Uma sugestão é &quot;pronta para correção automática&quot; somente quando seu link de produto é relevante e sua pontuação é a principal em cada medida. Uma sugestão sem um link do produto pode chegar a &quot;Precisa de revisão&quot; no máximo.
- O link do produto e seu rótulo (relevante ou necessita de revisão).
- A palavra-chave primária e a classificação de pesquisa atual da página para ela.

As sugestões são priorizadas pela demanda de pesquisa para o tópico (o mais alto primeiro) e, em seguida, pelo tempo desde a última atualização (o mais antigo primeiro), para que suas maiores oportunidades apareçam no topo.

## Revisar e implantar

Para cada sugestão, é possível:

- **Editar antes de implantar:** é possível ajustar o parágrafo atualizado antes de implantá-lo. Sua edição é salva junto com a sugestão original. Para proteger o site, uma edição pode conter somente texto e os links sugeridos. A implantação permanece desativada para uma edição que não pode ser aplicada com segurança, por exemplo, quando é muito longa, contém outra formatação ou a sugestão foi gerada novamente desde que você fez a edição.
- **Implantar no AEM as a Cloud Service:** as sugestões &quot;Autofix-ready&quot; e &quot;Precisa de revisão&quot; podem ser implantadas. O Adobe Brand Visibility faz a menor alteração possível no AEM, testa-a em uma cópia do site e confirma que o texto atualizado é exibido na página renderizada antes de aplicá-lo ao site que está no ar.

## Implantação da otimização

A Atualização de conteúdo aplica atualizações aprovadas diretamente ao conteúdo da página no Adobe Experience Manager. Ele atualiza o campo de conteúdo que contém o parágrafo de abertura, de modo que a atualização se torne parte do conteúdo criado, em vez de uma versão separada apresentada na borda.

A implantação está disponível somente para sugestões qualificadas em sites configurados para implantação do Adobe Experience Manager as a Cloud Service. Você deve ter as permissões necessárias para atualizar o conteúdo afetado.

1. Selecione as sugestões que deseja aplicar.
2. Selecione **Implantar otimizações**.
3. Revise as atualizações selecionadas na caixa de diálogo de revisão da implantação.
4. Selecione **Implantar na origem** para enviar as atualizações.

>[!NOTE]
>
>Implantar uma otimização de atualização de conteúdo atualiza o ambiente de criação do AEM. Ele não publica automaticamente as alterações no site que está ativo.

### Revisão das alterações no AEM

Verifique o resultado da implantação para cada sugestão selecionada. Se não for possível aplicar uma sugestão, revise o motivo relatado antes de tentar novamente. Selecionar várias sugestões não significa que cada atualização foi implantada com êxito.

Depois de uma implantação bem-sucedida, abra a página afetada no autor do AEM. Revise o parágrafo de abertura atualizado no contexto da página completa, incluindo seu texto, uso de palavras-chave e qualquer link de produto ou serviço.

### Publicação do conteúdo atualizado

Quando estiver satisfeito com a atualização, siga o fluxo de trabalho normal de revisão, aprovação e publicação do AEM.

Até que o conteúdo atualizado seja publicado, a atualização permanece no ambiente de criação. Depois de publicada, ela se torna parte da página pública. As atualizações de conteúdo do Source estão disponíveis para pessoas e agentes de IA, em vez de se limitarem aos agentes de IA.

Abra a página pública para confirmar se o parágrafo atualizado está visível. Mecanismos de pesquisa e mecanismos de resposta de IA podem levar tempo para descobrir a atualização publicada.

### Revertendo uma atualização

Reverter uma atualização restaura o conteúdo anterior no autor do AEM. Revise o parágrafo restaurado antes de publicá-lo.

Se a atualização já tiver sido publicada, publique o conteúdo restaurado por meio do fluxo de trabalho normal do AEM para que a alteração também seja refletida no site ativo. A restauração do conteúdo somente no autor não atualiza a página publicada.
