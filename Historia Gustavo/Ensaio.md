# Guia de ensaio · Gustavo Souza Schroder

Reserve cerca de **1 minuto e 40 segundos** para sua parte. O professor aceitou **5 minutos para o grupo**, conforme a orientação repassada por Gustavo Souza Schroder. Use as pistas abaixo no ensaio. Na apresentação, conte a história de memória, guiado pelas imagens.

| Slide | Cena | Palavra na tela | Pista para a fala | Tempo |
| --- | --- | --- | --- | ---: |
| 1 | Lina na oficina com o cartão botânico | | Apresente Lina, a feira e o cartão pronto com sol e ramo. | 0:12 |
| 2 | Os pedidos chegam juntos | | Uma pessoa quer uma estrela azul. Outra quer a arte original. A fila cresce. | 0:13 |
| 3 | Lina refaz os cartões à mão | | Ela começa de uma folha vazia para cada pedido. Um ramo fica fora do lugar e ela precisa refazer o cartão. | 0:13 |
| 4 | A cópia e a estrela | | Lina guarda o cartão pronto, copia o desenho inteiro e cola a estrela na folha nova. O original serve ao próximo pedido. | 0:17 |
| 5 | O original e as cópias | Prototype | Revele o nome. O exemplar é o objeto configurado. O objeto sabe como se copiar. A nova instância já traz o desenho e recebe a estrela. | 0:19 |
| 6 | O editor de cartões | | No editor, a estrela vai no cartão duplicado. Compensa quando a montagem se repete. Camadas editáveis compartilhadas podem mudar o original. Para um cartão simples, criar direto basta. | 0:26 |
| 7 | Créditos do grupo | Texto livre | Reserve o slide de créditos para o encerramento do grupo. | |

Depois do slide 4, teste a história com alguém de fora da área. Pergunte por que a cópia resolveu a fila e o que acontece com o cartão guardado quando Lina cola a estrela. A resposta esperada é que ela reaproveita o trabalho anterior e consegue alterar cada cópia separadamente.

## Perguntas que podem aparecer

**Por que Prototype é criacional?** Porque descreve como obter uma nova instância a partir de um objeto existente. O clone pode começar com o mesmo desenho e ainda ter identidade própria.

**Qual é o risco da cópia rasa?** A cópia do cartão pode ficar apontando para as mesmas camadas mutáveis. Se alguém editar uma dessas camadas pela cópia, o original pode mudar junto. Uma camada editável precisa de uma cópia própria quando o requisito é editá-la separadamente.

**O clone tem de copiar tudo?** A operação segue as regras do objeto. Um novo cartão recebe um identificador próprio. Uma imagem de fundo imutável pode ser compartilhada com segurança. Recursos externos e dados de uso, como histórico, precisam de uma decisão específica.

**Como difere de Builder?** Builder organiza a montagem em etapas. Prototype parte de uma instância montada e a duplica. Um builder poderia preparar o primeiro cartão e o padrão Prototype reaproveitaria esse exemplar.

**Como difere de Singleton?** Singleton controla a existência de uma instância única no contexto da aplicação. Prototype permite criar novas instâncias independentes a partir de uma existente. A oficina pode guardar modelos diferentes, como o cartão botânico e outro de aniversário.

## Integração com o grupo

1. Junte as seis cenas de Gustavo Souza Schroder ao PDF do grupo mantendo a ordem. Preserve o nome Prototype apenas na quinta cena desta história.
2. Use um único slide de créditos no fim. O PDF desta parte reúne Alessandro Carvalho, Alexandre Souza, Gustavo Souza Schroder e o endereço do repositório.
3. Incorpore o conteúdo do README e mantenha a pasta `imagens/` com os créditos e arquivos citados. Ensaie as transições e cronometre o tempo do grupo inteiro.
