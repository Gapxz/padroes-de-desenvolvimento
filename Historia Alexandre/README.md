# O planetário de Joana

**Engenharia de Software II (ADS3N26-2) · Alexandre Souza Schroder · Builder**

Esta é a parte de Builder no trabalho em grupo sobre padrões de desenvolvimento. A [apresentação em PDF](Slides_Builder.pdf) acompanha a história em seis cenas. O [guia de ensaio](Ensaio.md) traz as falas e perguntas para a apresentação.

## 1. Personagem e cenário

Joana leva um planetário inflável de escola em escola. Na manhã da feira de ciências, ela monta a cúpula no ginásio. Lá dentro, um projetor transforma o teto num céu que a turma pode observar sentada no chão.

## 2. O problema

Logo cedo, a professora do quinto ano pede uma sessão curta sobre a Lua. Pouco depois, o clube de astronomia reserva a cúpula para identificar constelações com um controle interativo. Joana vai usar o mesmo projetor, mas cada sessão exige imagens, narração e recursos diferentes.

## 3. A tentativa ingênua

Joana configura cada sessão de uma vez só, copiando opções de anotações soltas. No ensaio, a imagem da Lua aparece acompanhada da narração das constelações. Com as duas turmas quase na porta, Joana precisa conferir campo por campo para descobrir o que ficou misturado.

## 4. A virada

Joana escreve uma ficha com a ordem de montagem. Primeiro carrega a projeção, depois configura a narração e, quando a sessão pede, habilita o controle. Prepara cada sessão desde o início, numa ficha nova. A montagem da Lua termina com imagens das crateras e uma narração curta. A montagem de constelações inclui um mapa celeste, outra narração e o controle para localizar estrelas.

## 5. A revelação

**Builder** é um padrão criacional que organiza a construção de um objeto em etapas. No software do planetário, cada builder concreto configura uma versão da sessão. As duas versões seguem operações conhecidas pelo cliente. Um **Diretor** pode concentrar a sequência para que o programa consiga repeti-la sempre que precisar.

| Na história | No padrão | No aplicativo do planetário |
| --- | --- | --- |
| A escolha do tema para cada turma | Cliente | A tela de agendamento escolhe o builder e pede a montagem |
| As etapas comuns da ficha | Interface Builder | Define as operações de configurar a projeção, a narração e o controle |
| A preparação específica de cada tema | Builders concretos | O builder da Lua e o das Constelações preenchem cada etapa com seus próprios recursos |
| A ordem que Joana segue para montar a sessão | Diretor, opcional | Executa as etapas comuns e inclui o controle quando a configuração pede |
| A sessão pronta para abrir na cúpula | Produto | O objeto `Sessao` reúne a configuração entregue ao projetor |

Na analogia, Joana prepara o material e segue a ordem da ficha. No programa, o Diretor cuida da ordem e os builders implementam cada etapa. Ao final, o cliente obtém a sessão pronta chamando `obterResultado()` no builder.

## 6. A moral

| Mesmo pedido | Sem o padrão | Com o padrão |
| --- | --- | --- |
| Sessão curta sobre a Lua | A tela envia de uma vez os arquivos e todas as opções, até as que ficam vazias. | O builder da Lua monta a projeção e a narração. O Diretor encerra a montagem sem adicionar o controle. |
| Sessão interativa sobre constelações | A tela repete parte da configuração e precisa encaixar o controle na ordem correta. | O builder de Constelações usa as mesmas etapas comuns. O Diretor também chama a etapa do controle. |

**Pontos fortes.** O cliente consegue pedir sessões completas sem conhecer os detalhes da montagem. A mesma rotina atende a mais de uma versão e cada etapa tem um nome explícito. O builder pode validar as partes obrigatórias antes de entregar o produto.

**Pontos fracos.** O contrato, os builders concretos e o Diretor acrescentam código. Para um objeto com poucos campos e uma única forma de montagem, um construtor simples costuma ser suficiente. Quando um builder guarda estado entre várias montagens, o programa precisa reiniciá-lo a cada sessão. Neste exemplo, a tela cria um builder novo para cada pedido.

**Exemplo de chamada em pseudocódigo**

```text
lua = LuaBuilder()
diretor.montar(lua, comControle = falso)
sessaoLua = lua.obterResultado()

constelacoes = ConstelacoesBuilder()
diretor.montar(constelacoes, comControle = verdadeiro)
sessaoConstelacoes = constelacoes.obterResultado()
```

## Fontes das imagens

As cenas são ilustrações fictícias geradas com a ferramenta ImageGen do ChatGPT. A [folha de cenas](imagens/Cenas_Planetario.png) apresenta as seis imagens em ordem de leitura. O [prompt da ilustração](imagens/Prompt_da_ilustracao.txt) registra o pedido de geração.

## Referências

- REFACTORING.GURU. *Builder*. Referência para a definição do padrão e os papéis do Builder e do Diretor. [Página do padrão](https://refactoring.guru/pt-br/design-patterns/builder).
- SOUZA SCHRODER, Gustavo. *A oficina de cartões de Lina*. Referência para a estrutura da história e da apresentação. [Repositório do grupo](https://github.com/Gapxz/padroes-de-desenvolvimento/tree/main/Historia%20Gustavo).
