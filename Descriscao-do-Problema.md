# As contas conjuntas
Como sempre, o governo resolveu arrancar dinheiro das pessoas: cada vez que uma quantia é
transferida entre contas bancárias, uma taxa de 1% é cobrada e a única exceção é quando as
contas são do mesmo correntista. Esta facilidade também vale para contas conjuntas: se existe
um correntista em comum entre as contas, não se paga a taxa.

Você foi contratado por uma fundação humanitária que tenta evitar (dentro da lei) que
as pessoas paguem impostos injustos. A fundação tem uma lista enorme de pessoas que tem
contas conjuntas, e presta o seguinte serviço para a sociedade: quando a pessoa A deseja
transferir dinheiro para a pessoa B e não tem conta conjunta com ela, a fundação tenta achar
uma sequência de pessoas que tem contas conjuntas umas com as outras, começando com A e
terminando em B, o que faz a quantia chegar até B sem pagar taxa.

**Seu problema** é **_examinar uma lista de contas_** e depois **_determinar o menor caminho para_**
**_as transferências_** e cumprir a tarefa, economizando milhões para os pagadores de impostos.

A entrada começa com o número k de contas conjuntas.
Em seguida há uma linha para cada uma das k contas
com o número da conta e os nomes dos seus correntistas.
Para facilitar cada conta conjunta só tem dois correntistas,
mas uma pessoa pode ter várias contas com outras
pessoas. Por último há os nomes de dois correntistas e
**_você deve achar o menor caminho para fazer a conexão_**
**_entre eles._**