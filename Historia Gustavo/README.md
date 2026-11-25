# A oficina de cartões de Lina

**Engenharia de Software II (ADS3N26-2) · Gustavo Souza Schroder · Prototype**

Este material cobre a parte de Gustavo Souza Schroder no trabalho em grupo com Alessandro Carvalho e Alexandre Souza. O grupo escolheu Singleton, Prototype e Builder. A apresentação de Prototype está em [Slides_Prototype.pdf](Slides_Prototype.pdf). O [guia de ensaio](Ensaio.md) acompanha as seis cenas e prepara para as perguntas.

## 1. Personagem e cenário

Lina faz cartões ilustrados numa pequena oficina do bairro. Para a feira de domingo, ela prepara um cartão botânico com um sol amarelo e um ramo verde. Escolhe as cores, acerta a posição do ramo e guarda uma versão pronta sobre o balcão.

## 2. O problema

Os pedidos começam a chegar juntos. Uma cliente quer aquele mesmo cartão com uma estrela azul. Outra prefere a arte sem mudanças. Cada pedido tem um detalhe próprio, mas quase todo o desenho se repete. Com a fila crescendo, Lina precisa entregar variações que mantenham o desenho que os clientes escolheram.

## 3. A tentativa ingênua

Lina pega uma folha em branco para cada pedido. Mede a posição dos elementos, refaz o sol, desenha o ramo e só depois aplica o detalhe. Num dos cartões, o ramo sai do lugar. Ela precisa refazer o trabalho e os pedidos se acumulam.

## 4. A virada

Lina percebe que o cartão pronto já reúne tudo o que ela repete. Guarda esse exemplar na oficina e passa a copiá-lo na copiadora colorida. Quando sai a primeira cópia, acrescenta a estrela azul naquela folha. O exemplar original continua disponível com o mesmo sol e o mesmo ramo. Se alguém quiser o cartão sem estrela, basta tirar outra cópia do original.

## 5. A revelação

Essa ideia é a do **Prototype**, um padrão criacional do GoF. O cliente do software escolhe um objeto existente e pede uma cópia pela operação comum de clonagem. O próprio objeto sabe como copiar seu estado. O resultado é uma nova instância, inicialmente com a configuração do original, que pode ser personalizada para o novo pedido.

| Na oficina | No padrão | No editor de cartões |
| --- | --- | --- |
| Lina escolhe um exemplar e pede a cópia | Cliente, quem inicia a criação por clonagem | A ação de duplicar o cartão selecionado |
| Um cartão pronto de que se pode tirar uma cópia | Prototype, contrato comum de clonagem | Cartões duplicáveis oferecem a mesma operação de cópia |
| O exemplar botânico com sol e ramo já posicionados | Protótipo concreto, objeto com estado configurado | A instância do cartão botânico com suas camadas e posições |
| A copiadora reproduz o cartão escolhido | Operação de clonagem. No software, o objeto define o que copiar | O cartão cria uma nova instância e copia as partes editáveis necessárias |
| Uma nova folha com o mesmo desenho | Clone, nova instância | Novo cartão com identidade própria e a configuração inicial do original |
| A estrela azul vai apenas na nova folha | Personalização do clone após a criação | Uma nova camada entra só no cartão duplicado |
| Lina guarda o original e escolhe qual exemplar copiar | Catálogo de protótipos, opcional | Uma coleção de cartões configurados pode facilitar a seleção |

Na analogia, a copiadora é uma máquina separada. A correspondência é com a **operação** de copiar. No padrão, a lógica de cópia pertence ao tipo de objeto que conhece seu estado. A cópia de papel também é plana. No editor, o novo cartão preserva as camadas editáveis.

## 6. A moral

Em um editor de cartões, o caso aparece no comando de duplicar um cartão já configurado. O PowerPoint oferece uma ação familiar para comparar com isso: duplicar um slide mantém seu conteúdo como ponto de partida para a edição. A documentação da Microsoft descreve esse comportamento. O editor de cartões aqui é um exemplo de como implementá-lo com Prototype. [Microsoft Support](https://support.microsoft.com/en-us/powerpoint/training/add-rearrange-duplicate-and-delete-slides-in-powerpoint)

| Mesmo pedido | Sem o padrão | Com o padrão |
| --- | --- | --- |
| Cartão botânico com estrela azul | Lina redesenha cada elemento. No editor, o usuário recomeça de um cartão vazio e recoloca as camadas, cores e posições. | Lina copia o exemplar e cola a estrela na nova folha. No editor, a ação duplica o cartão selecionado e acrescenta a estrela à nova instância. |
| Outro pedido do botânico original | O usuário precisa reconstruir novamente o cartão com a configuração de origem. | O usuário duplica o próprio original. A versão anterior com estrela fica separada. |

**Pontos fortes.** Reaproveita configurações trabalhosas, reduz a remontagem de objetos parecidos e permite que o cliente solicite a cópia pelo mesmo contrato, sem conhecer os detalhes de cada tipo de cartão. É útil quando há muitas variações pequenas de objetos prontos.

**Pontos fracos.** É preciso definir o que ganha uma cópia própria, o que pode ser compartilhado e quais dados precisam ser renovados. Se os cartões compartilham a mesma lista mutável de camadas, uma estrela inserida na cópia também pode aparecer no original. Duplicar objetos ligados a recursos externos pode exigir regras adicionais. Para um cartão simples, sem configurações para preservar, criar um novo diretamente costuma ser mais claro.

**Regra de cópia no editor.** O clone recebe um novo identificador. Camadas e listas editáveis ganham cópias próprias. A arte de fundo pode ser compartilhada se for um recurso imutável. Uma cópia rasa da lista preservaria as referências às camadas. Se cada camada também puder mudar, copie as camadas editáveis para dar independência à versão nova. [Oracle, documentação de `Object.clone()`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone())

## Fontes das imagens

Os slides 1 a 6 usam cenas de uma ilustração original gerada para este trabalho com a ferramenta ImageGen do ChatGPT. A [folha de cenas](imagens/Cenas_Oficina.png) contém as seis imagens, na ordem de leitura. O slide de créditos é tipográfico. O pedido de geração está em [Prompt_da_ilustracao.txt](imagens/Prompt_da_ilustracao.txt).

## Referências

- SENAC. *Engenharia de Software II. Padrões de Desenvolvimento*. Enunciado no Blackboard. [Descrição Trabalho](https://senac.blackboard.com/ultra/courses/_317544_1/file/_16054025_1?courseId=_317544_1).
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994. [Editora](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780321770462).
- REFACTORING.GURU. *Prototype*. Leitura indicada no enunciado. [Página do padrão](https://refactoring.guru/pt-br/design-patterns/prototype).
- ORACLE. *Java SE 17 API. Object.clone()*. [Documentação](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()).
- MICROSOFT SUPPORT. *Add, rearrange, duplicate, and delete slides in PowerPoint*. [Documentação](https://support.microsoft.com/en-us/powerpoint/training/add-rearrange-duplicate-and-delete-slides-in-powerpoint).
