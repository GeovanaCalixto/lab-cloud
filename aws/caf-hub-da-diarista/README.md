# Estudo prático: AWS CAF e Hub da Diarista

**Status:** em andamento. Este é um exercício conceitual, não uma implementação do plano no Hub nem uma migração realizada.

## Contexto

Estou explorando uma ideia ainda em avaliação: oferecer um plano mensal para clientes frequentes do Hub da Diarista. Parto do cenário em que uma cliente pode contratar serviços por data e pagar 40% antecipadamente, mas a demanda pontual acontece sem que eu saiba previamente quando cada contratação virá.

O plano seria uma alternativa, não uma obrigação para todas as clientes. Como exemplo, poderia incluir duas diárias por mês, com escolha das datas, evitando que a cliente precise contratar separadamente cada serviço. As condições ainda precisariam ser definidas.

## Objetivo do exercício

Quero usar o exemplo para praticar as perspectivas e as fases do AWS Cloud Adoption Framework e compreender como o AWS Well-Architected pode complementar a análise da solução.

## Perspectiva de Negócios: resultado esperado

Quero avaliar se a mensalidade pode fortalecer a fidelização, ampliar o tempo de relacionamento e o valor gerado por cliente ao longo desse relacionamento (lifetime value). Também busco receita recorrente e maior previsibilidade para o fluxo de caixa, já que os pagamentos do plano estariam associados a datas mensais. Esses benefícios são hipóteses, não resultados comprovados.

O plano também precisaria ser prático para a cliente: ela teria uma frequência de serviços prevista e escolheria as datas de sua preferência. Nem todas as clientes precisariam aderir.

A precificação deve fazer sentido para a cliente e para o negócio, considerando os custos envolvidos e a quantidade de diárias incluídas, para evitar prejuízo. O preço e as condições de duração, inclusive uma eventual contratação anual, ainda precisariam ser avaliados.

## Primeiras necessidades para a mudança

- Atualizar a plataforma para apresentar a opção de plano e explicar claramente como funcionaria.
- Avaliar a precificação, os custos e as condições.
- Comunicar os planos às clientes.
- Planejar como a operação funcionaria na prática.

Esses pontos envolvem diferentes perspectivas do CAF, incluindo Negócios, Plataforma, Pessoas e Operações.

## Perspectiva de Pessoas: envolvidos e alinhamento

- **Eu:** cuidaria da parte técnica da plataforma e participaria da definição dos valores e da comunicação.
- **Minha mãe:** alinharia comigo os valores e o que faz sentido para o trabalho dela e para o negócio na prática.
- **Clientes:** seriam ouvidas e informadas sobre a proposta. Antes de pensar em implementar, poderíamos perguntar o que acham da ideia e usar as respostas para avaliar o interesse e ajustar a proposta.

A pesquisa com as clientes é uma possibilidade para validar a ideia; ainda não foi realizada como parte deste exercício.

## Perspectiva de Governança: acompanhamento

Para avaliar se o plano estaria dando certo, observaria se as clientes demonstram interesse e realmente contratam essa modalidade. Ao longo de um período mais longo, como o exemplo de um plano de 12 meses, buscaria entender a experiência delas e se o negócio consegue atender a essa necessidade de maneira saudável. A duração e os resultados são hipotéticos; não são um plano contratado nem uma avaliação já realizada.

Não precisaria esperar o fim do período para acompanhar a saúde do fluxo de caixa, o retorno do plano e os feedbacks e pedidos de suporte das clientes. Essas observações poderiam ajudar a identificar necessidades de ajuste ao longo do caminho.

Também preciso alinhar como lidar com a mudança de uma data escolhida pela cliente e qual prioridade seria dada às solicitações dentro dos planos. Essas regras ainda não foram definidas.

## Perspectiva de Plataforma: situação atual e proposta

Hoje, a cliente se cadastra uma vez e acessa sua conta para agendar. Dados como endereço e características do imóvel ficam disponíveis e podem ser editados. Ela escolhe a data, realiza o pagamento e confere o agendamento na agenda; se houver um problema, pode entrar em contato com o suporte para correção.

Para o exercício, imagino adaptar o cadastro e o painel para escolher entre contratação por serviço ou planos, cujos nomes e condições ainda preciso definir. No painel, a cliente poderia consultar seus direitos, a quantidade de diárias incluídas, definir ou alterar datas e gerenciar a opção escolhida. A possibilidade de datas padrão também seria avaliada.

Como hipótese a estudar, considero um contrato mínimo de 12 meses com pagamento mensal ou anual e possibilidade de cancelamento. A eventual multa, as condições de cancelamento e a regulamentação aplicável precisam ser verificadas antes de qualquer decisão.

Também avalio formas de pagamento recorrente conforme a necessidade da cliente, como cartão, débito automático ou Pix Automático, sem boleto na proposta inicial. A disponibilidade e a implementação dessas opções ainda precisam ser verificadas. Nada disso foi implementado neste exercício.
