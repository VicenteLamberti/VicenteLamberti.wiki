Teste de Unidade
- Testar todos os cenários de criação do objeto
	- Somente com os parametros obrigatórios
	- Com todos os parâmetros
        - Sem os parametros do default para verificar se constroi do jeito certo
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

Atualizacao
Não precisa de todos os cenários, somente cada fluxo do use case. Exemplo: se ocorrer um erro de dominio o que ele faz? ai tem que ter um teste
se ocorrer outro erro de dominio, tem uma tratativa diferente? tem que ter teste
Testar somente se ocorrer um erro de gateway
caso ocorrer um erro de gateway mas for uma tratativa diferente ai seria outro teste
    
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
Atualizacao
Não precisa de todos os cenários, somente cada fluxo do use case. Exemplo: se ocorrer um erro de dominio o que ele faz? ai tem que ter um teste
se ocorrer outro erro de dominio, tem uma tratativa diferente? tem que ter teste
Testar somente se ocorrer um erro de gateway
caso ocorrer um erro de gateway mas for uma tratativa diferente ai seria outro teste

--------------------------
Teste de Gateway
- Realizar somente o que o gateway faz, 
Find by id active, verficar se trouxe, veriricar se trouxe somente ativo , verificar se trouxe empty


--------------------------
Teste de API

- Criar todos os cenários mesmo que seja Mockado.
	- Mock de retorno de use case Boolean, testar true e false
	- Mock de retorno de use case Optional, testar empty e não,
	- Mock de retorno de use case List, testar empty e não,
	- Mock de retorno de use case de exception, testar uma vez só. Exemplo: When usecase call, do throw exception

Atualizacao
Não precisa de todos os cenários, somente o fluxo do use case, sucesso e se ocorreu um erro no use case, como o controller não tem tratativa na teoria seria somente esses . Exemplo: use case pode retornar um empty, u output e dar excecao seriam somente esses 3 testes

--------------------------
Teste de E2E  discutir
- Replicar Teste de Use Case IT 
- Não utilizar o given do MockDsl para criar registros necessários
- Retorno do MockDSL, deve ser o ResultMatchers, porque se eu precisar transformar em objeto é fácil, e quando for erro é mais fácil para pegar o JSONPATH