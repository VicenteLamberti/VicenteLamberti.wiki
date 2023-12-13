Teste de Unidade
- Testar todos os cenários de criação do objeto
	- Somente com os parametros obrigatórios
	- Com todos os parâmetros
	- Boolean true e false
	- List empty e não
- Testar todos os erros de validação
- Testar todos os métodos a parte da classe

-------------------------------
Teste de Use Case
- Criar todos os cenários mesmo que seja Mockado.
	- Mock de retorno de gateway Boolean, testar true e false
	- Mock de retorno de gateway Optional, testar empty e não,
	- Mock de retorno de gateway List, testar empty e não,
	- Mock de retorno de gateway List, que tem if no tamanho, testar todos os cenários
	- Mock de retorno de gateway de exception, testar uma vez só. Exemplo: When gateway call, do throw exception



--------------------------
Teste de Use Case IT
- Replicar Teste de Use Case
- Testar todos os casos de exception.
	- Not found, domain exception, notification exception

--------------------------
Teste de Gateway
- Replicar Teste de Use Case IT ******* talvez não


--------------------------
Teste de API
- Criar todos os cenários mesmo que seja Mockado.
	- Mock de retorno de use case Boolean, testar true e false
	- Mock de retorno de use case Optional, testar empty e não,
	- Mock de retorno de use case List, testar empty e não,
	- Mock de retorno de use case de exception, testar uma vez só. Exemplo: When usecase call, do throw exception

--------------------------
Teste de E2E 
- Replicar Teste de Use Case IT 
- Não utilizar o given do MockDsl para criar registros necessários