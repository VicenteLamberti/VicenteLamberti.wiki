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
	- Mock de retorno de gateway Pagination, testar empty e não, não precisa simular ASC, sort by, terms, porque não faz sentido simular todos retornos, porque se mudarem algo o teste não vai quebrar, só criar todos os cenários se for pra replicar no IT
	- Mock de retorno de gateway List, que tem if no tamanho, testar todos os cenários
	- Mock de retorno de gateway de exception, testar uma vez só. Exemplo: When gateway call, do throw exception
        - Validação de output, deve validar exatamente os campos (expectedName, actualOutput.name), e não (expectedCashRegister.getName, actualOutput.name), porque se no from alterar algo, vai passar o teste mesmo errado
    
--------------------------
Teste de Use Case IT
- Replicar Teste de Use Case
- Teste de paginação deve conter todos os cenários, já que no Teste de Use Case, não foi contemplado todos
        - Paginação
        - Sort
        - Direction
        - Search
        - Total paginação e total de items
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
- Retorno do MockDSL, deve ser o ResultMatchers, porque se eu precisar transformar em objeto é fácil, e quando for erro é mais fácil para pegar o JSONPATH