# Guia de ensaio · Alexandre Souza Schroder

Reserve cerca de **1 minuto e 40 segundos** para as seis cenas. Use as imagens como pistas e deixe o nome do padrão para a quinta cena.

| Slide | Cena | Pista para a fala | Tempo |
| --- | --- | --- | ---: |
| 1 | A cúpula no ginásio | Apresente Joana e o planetário inflável que ela leva para a feira da escola. | 0:12 |
| 2 | Duas turmas, dois pedidos | Uma professora quer mostrar a Lua. O clube de astronomia quer procurar constelações com um controle. | 0:13 |
| 3 | O ensaio dá errado | Joana passa as opções das anotações para o aplicativo de uma vez. A Lua aparece com a narração das constelações. | 0:13 |
| 4 | Uma ficha para montar | Ela separa a configuração em etapas. Carrega a projeção, ajusta a narração e inclui o controle quando a sessão pede. | 0:17 |
| 5 | Builder | Diga o nome do padrão. O Diretor chama os passos na ordem. Cada builder sabe como preparar o seu tema, e o programa recebe a sessão pronta no final. | 0:20 |
| 6 | Dentro do planetário | Mostre como a rotina atende duas sessões com partes diferentes. Vale a pena quando a montagem se repete e tem variações. Para um objeto simples, o custo de criar as classes pode superar o benefício. | 0:25 |
| 7 | Créditos | Use no encerramento ou aproveite um único slide de créditos do grupo. | |

## Perguntas que podem aparecer

**Por que Builder é criacional?** Porque define como montar e entregar uma instância, separando as etapas da construção do uso da sessão pronta.

**O que o Diretor faz?** Ele conhece a ordem dos passos e determina quais chamar para cada montagem. É opcional. Com poucas receitas de montagem, o próprio cliente pode chamar os passos.

**O que os dois builders têm em comum?** Os dois sabem configurar projeção, narração e controle, seguindo a mesma interface. Cada implementação seleciona os recursos do seu tema. Na sessão da Lua, a sequência termina sem chamar a etapa do controle.

**Como evitar que a narração de um tema passe para outro?** A tela solicita um builder novo para cada sessão. A validação final também confere se a projeção e a narração previstas para aquele tema estão presentes antes de entregar a sessão.

**Como se relaciona com os outros padrões do grupo?** Builder monta uma sessão em etapas. Prototype duplica uma sessão existente para reaproveitar a configuração. Singleton define uma única instância para algo que precise ser único no contexto do sistema.
