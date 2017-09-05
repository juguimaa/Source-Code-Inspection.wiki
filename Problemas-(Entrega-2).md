1.	(Gravidade: alta) No CSU01 o sistema deveria verificar o valor da passagem e fazer a analise caso precise de troco, caso não tenha o valor do troco na maquina o sistema impede o usuário de comprar (Omissao)

2.	(Gravidade: media) Ainda no CSU01 o sistema deveria ter um método de exceção para se o usuário inserir na maquina um valor menor ao cobrado na passagem assim cancelando a compra e devolvendo o valor inserido (Dados)

3.	(Gravidade: baixa) No CSU02 o sistema poderia ter a opção de imprimir mais de um bilhete de uma só vez evitando o trabalho do usuário de ter que fazer diversas vezes a mesma sequencia de ações (Omissao)

4.	(Gravidade: baixa) NO CSU03 o sistema pode trabalhar apenas com cédulas ao invés de moedas-papel, facilitaria a vida do usuário e do método de troco (Omissao)

5.	(Gravidade: media) O sistema possui uma informação redundante no momento que solicita o troco pois um das funções zera o saldo (Pois o troco foi dado) e na outra ele mostra o saldo que seria de 0$ o que á esta subentendido pelo usuário após receber o troco (Ambiguidade)

6.	(Gravidade: alta) No CSU02 o programa não cumpre o requisito de debitar o valor do saldo após o bilhete ser emitido sendo um (Fato incorreto) 

