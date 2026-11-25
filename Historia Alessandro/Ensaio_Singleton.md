# Guia de ensaio · Singleton

Conte a história de memória, guiado pelas imagens. Os tempos abaixo são uma sugestão de cerca de **1 min 40 s** para esta parte. Ajuste ao tempo total que o grupo combinar com o professor (o enunciado fala em 7 a 20 minutos, com todos os integrantes falando).

| Slide | Cena | Palavra na tela | Pista para a fala | Tempo |
| --- | --- | --- | --- | ---: |
| 1 | A praça, a rodoviária e a padaria do Seu Raul | | Apresente Seu Raul, a praça e o ônibus que sai todo dia no mesmo horário. Todo mundo precisa saber que horas são. | 0:12 |
| 2 | Uma pessoa correndo atrás de um ônibus que está saindo | | A padaria diz que faltam 5 minutos, a farmácia diz 10, e o ônibus sai no meio da conversa. Mais lojas, mais relógios, mais gente perdendo o ônibus. | 0:15 |
| 3 | Três lojas, cada uma com um relógio de parede diferente | | Cada dono acerta o seu relógio de manhã, até alguém esquecer. No horário de verão são dez relógios para acertar à mão, e sempre sobra um errado. | 0:18 |
| 4 | O relógio grande da praça, todos olhando para ele | | A prefeitura instala um só, no meio da praça. Ninguém põe outro. Todos olham para o mesmo, e ajusta-se em um lugar só. | 0:20 |
| 5 | O relógio em destaque | Singleton | Revele o nome. Uma única instância e um ponto de acesso que todos usam. Faça a ligação com a tabela do Readme, de memória. | 0:17 |
| 6 | Uma balança | Quando? | Em software: configurações, logs, identificadores, conexão com o banco. Vale quando ter duas versões seria erro. Atrapalha: relógio quebrado quebra para todos, dependências escondidas, testes difíceis, concorrência. | 0:18 |

Depois do slide 4, teste a história com alguém de fora da área e pergunte por que um relógio só é melhor. A resposta esperada: todo mundo vê a mesma hora e o ajuste é feito em um lugar só.

## Perguntas que podem aparecer

**O que é o Singleton e que problema resolve?** Garante que exista uma única instância de uma classe e oferece um ponto de acesso a ela. Resolve o problema de ter várias versões do mesmo estado que se contradizem.

**Por que é um padrão criacional?** Porque trata de como e quantas instâncias de um objeto podem ser criadas.

**Qual a diferença entre Singleton e uma variável global?** A variável global não impede que alguém crie outra instância. O Singleton controla a própria criação (construtor privado) e pode criar a instância só quando for preciso.

**Por que o Singleton atrapalha os testes?** Porque qualquer classe pode chamar a instância global, então a dependência fica escondida. É difícil trocar por um objeto falso, e o estado de um teste pode vazar para o seguinte.

**O que acontece com várias execuções ao mesmo tempo (threads)?** Duas podem tentar criar a instância juntas e gerar duas. A criação precisa ser protegida para continuar sendo única.

**Quando não usar?** Quando não há motivo real para existir uma só instância, ou quando a facilidade de testar e de trocar o objeto é mais importante. Usar só por comodidade de acesso global é um sinal de alerta.

**Como difere de Prototype?** O Prototype cria várias instâncias independentes copiando uma existente. O Singleton restringe a uma só.

**Como difere de Builder?** O Builder monta um objeto complexo em etapas. O Singleton não monta nada: só garante que há uma instância.

**Como a analogia mapeia no padrão?** Relógio único da praça = instância única. Regra de que ninguém põe outro relógio = construtor privado. Olhar para o relógio da praça = método de acesso global. Relógio de parede em cada loja = solução sem o padrão.

## Cuidados com as regras

- Nenhum slide tem texto: relógios só com ponteiros, sem números legíveis (número conta como palavra).
- O nome Singleton aparece apenas no slide 5.
- Não ler roteiro: use as pistas só no ensaio.
- Se o grupo juntar os slides num único PDF, mantenha um só slide de créditos no final.
