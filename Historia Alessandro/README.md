# O relógio da praça

**Engenharia de Software II · Padrões de Desenvolvimento · Singleton**

Este material cobre a parte do Singleton, um padrão criacional do GoF, no trabalho em grupo. A história é original e independente das histórias dos demais padrões do grupo.

## 1. Personagem e cenário

Seu Raul tem uma padaria numa cidade pequena. Em frente à rodoviária há uma praça cercada de lojas. O ônibus para a capital sai todo dia no mesmo horário, e todo mundo ali precisa saber que horas são.

## 2. O problema

Cada loja tem o seu relógio de parede, e cada um marca uma hora um pouco diferente. A padaria diz que faltam 5 minutos, a farmácia diz que faltam 10, e o ônibus sai no meio dessa conversa. Com mais lojas, mais relógios e mais discussão, as pessoas perdem o ônibus.

## 3. A tentativa ingênua

Cada dono promete acertar o seu relógio pelo celular de manhã. Funciona até alguém esquecer, ou o relógio atrasar de novo. Quando muda o horário de verão, são dez relógios para acertar à mão, e sempre sobra um errado.

## 4. A virada

A prefeitura instala **um único relógio grande no meio da praça**, que todos enxergam de qualquer lugar. Os donos tiram os relógios das paredes e passam a olhar para o mesmo. Se a hora precisar de ajuste, acerta-se um relógio só, e todo mundo vê a mudança junto.

## 5. A revelação

Essa ideia é a do **Singleton**, um padrão criacional do GoF. Ele garante que uma classe tenha uma única instância e fornece um ponto de acesso global a ela.

| Na história | No padrão |
| --- | --- |
| O relógio único da praça | A instância única |
| A regra "só a prefeitura instala relógio; ninguém põe outro" | Construtor privado |
| Olhar para o relógio da praça | Método de acesso global (`getInstance`) |
| Instalar o relógio só quando a praça for inaugurada | Criação sob demanda (lazy), opcional |
| Um relógio de parede em cada loja | A solução sem o padrão: várias instâncias que divergem |
| Mudar o horário de verão em um lugar só | O estado muda em um ponto e todos veem |
| O relógio quebrado para a cidade inteira | Ponto único de falha (ponto fraco) |

## 6. A moral

**Onde aparece em software:** configurações do sistema, gerador de identificadores, registro de logs e conexão com banco de dados. Nesses casos, ter duas versões seria um erro.

**Quando vale:** quando precisa existir exatamente uma instância e todos devem enxergar o mesmo estado.

**Quando atrapalha:**
- Se o relógio quebra, quebra para todo mundo.
- Qualquer parte do programa pode mexer nele sem avisar, o que esconde dependências e dificulta os testes.
- Com vários programas rodando ao mesmo tempo, dois podem tentar acertá-lo juntos e se atropelar (concorrência).

### Sem o padrão x com o padrão (mesmo cenário)

| Mesma situação | Sem o padrão | Com o padrão |
| --- | --- | --- |
| Muda o horário de verão | Acertam-se dez relógios, e um sempre fica errado | Acerta-se um relógio e todos veem |
| Abre uma loja nova | Ela compra mais um relógio, que diverge | Ela olha para o relógio da praça |
| Alguém pergunta as horas | Cada loja responde uma hora | Todos respondem a mesma hora |

## Pontos fortes e fracos

**Pontos fortes**
- Só existe uma versão do dado, e todos veem a mesma coisa.
- A mudança é feita em um único lugar.
- Dá acesso controlado à instância.
- Permite criar a instância só quando for necessária.

**Pontos fracos**
- Esconde dependências, porque qualquer classe pode chamar a instância global.
- Dificulta os testes, porque é difícil trocar por um objeto falso e o estado pode vazar de um teste para outro.
- Aumenta o acoplamento.
- Exige cuidado com concorrência, para que duas execuções simultâneas não criem duas instâncias.
- É um ponto único de falha.
- A classe cuida da própria criação além de fazer o seu trabalho, o que mistura responsabilidades.

## Fontes das imagens

Preencher conforme as imagens usadas (ferramenta, autor ou link). Lista das cenas:

1. A praça, a rodoviária e a padaria do Seu Raul.
2. Uma pessoa correndo atrás de um ônibus que está saindo.
3. Três lojas, cada uma com um relógio de parede diferente.
4. O relógio grande da praça, com todos olhando para ele.
5. O relógio em destaque (slide da revelação).
6. Uma balança (slide da moral).

Regra para as imagens: os relógios são analógicos, só com ponteiros, e nenhuma cena traz texto ou número legível.

**Prompt sugerido para gerar a ilustração** (ajustar à ferramenta usada):

> Ilustração em estilo de desenho colorido, sem nenhum texto ou número. Praça de cidade pequena em frente a uma rodoviária, com uma padaria e outras lojas ao redor. Cena [indicar a cena]. Relógios analógicos apenas com ponteiros, sem números.

## Referências

- REFACTORING.GURU. *Singleton*. Leitura indicada no enunciado. [Página do padrão](https://refactoring.guru/pt-br/design-patterns/singleton).
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- SENAC. *Engenharia de Software II. Padrões de Desenvolvimento*. Enunciado do trabalho.
