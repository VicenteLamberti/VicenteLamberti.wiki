
![image](https://user-images.githubusercontent.com/65092006/159256141-e01d3010-172f-4a89-9411-a11d38da8d4b.png)



Servelets

-Criação projeto web dynamic;
-Dentrode de webapp (antigo webcontent) consigo colocar os htmls;
-Servlet é o "servidorzinho", tomcat é servidorzão;
-Classe que vai ser um servlet deve herdar de HttpServlet, e deve sobreescrever o método service(httpserveletrequest/response)
-Classe que vai ser o servlet tem que ter a anotacao @WebServlet("urlPatterns" = "/qualquernome")
-Precisamos de um PrintWriter out = resp.getWriter();
-Com o out conseguimos escrever o nosso html;
out.println("<html>");
		out.println("<body>");
		out.println("oi");
		out.println("</body>");
		out.println("<html>");


-Form method post/get;
-button / input submit;
-Para o servlet aceitar só post, trocar o método service para doPost;

-Simulando um banco, criar uma classe com atributo static de lista;
-Dentro da classe banco criar um static {aqui colocar os objetos na lista} porque quando a VM subir já executa esse método;

-Criação JSP tag <% codigo aqui dentro%>;
-Agora não é mais necessário escrever html no servlet;
-Para chamar o JSP no servlet usa o request.getRequestDispatcher, para despachar essa requisição para frente;
-Para passar informacoes para o jsp	request.setAttribute("apelidoEmpresa", empresa.getNome() );
-o Objeto que é retornado, usa o metodo forward, passando o proprio request e response

-no JSP usa o getAttribute

-Ao inves disso é mais facil usar EL, expression language. Ai só usar ${apelido usado no servlet}

-Mas não faz loops, para isso adicionar a lib JSTL em WEB-INF/lib e  importar no jsp <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix = "c"%>

-exemplo de como fica um html

<ul>
		
			<c:forEach items="${empresas} var ="empresa">
				<li>${empresa.nome}</li>
			</c:forEach>
		</ul>
-Por baixo dos panos a variavel empresa.nome = busca o getNome 


***-para mudar o nome da url (contexto) - properties do projeto -> web project settings

-O servlet ao inves de chamar um JSP, eu posso chamar outro servlet

-Mas chamar outro servlet através de redirecionamento server side, pode ser um problema, o correto é fazer
um redirecionamento client side. Ou seja o próprio navegador.

-Para fazer o redirecionamento, ao inves de utilizar o dispatcher , utilizar response.sendRedirect("listaEmpresas");

-Mapeando um servlet, pelo web.xml

	  <servlet>
		<servlet-name>QQCoisa</servlet-name>
  		<servlet-class>br.com.alura.gerenciador.servlet.OiMundoServlet</servlet-class>
  	  </servlet>
  
 	  <servlet-mapping>
		<servlet-name>QQCoisa</servlet-name>
  		<url-pattern>/olaaa</url-pattern>
  	  </servlet-mapping>



-o servlet é um singleton dentro do tomcat, porque ele é instanciado uma única vez. pelo proprio main do tomcat
-@WebServlet(urlPatterns = "/oiMundo", loadOnStartup=1) com esse loadOnStartup, o servlet já é instanciado na hora que sobe o tomcat


-***************DEPLOY

-Extrair nova instancia do tomcat(zip novamente em outra pasta), para ficar separado
-Exportar o projeto para .war
-Jogar o .war para a pasta nova do tomcat
-jogar o .war na pasta de deploy, no caso do tom cat webapp
-subir o tomcat pela linha de comando, entrar na pasta do novo tomcat pelo cmd > pasta bin
-rodar o startup.bat

***Para adicionar a variavel de ambiente
ver onde esta instalado
C:\Program Files\Java\jdk1.8.0_202

-variaveis de ambiente > variaveis de ambiente de novo > clicar em novo > nome da variavel ( se for jdk - JAVA_HOME) (se for jre JRE_HOME) 
-no campo valor da variavel colocar o caminho
-reiniciar



 


-------------------------------

Criando controllers

-foi criados classes para cada metodo, para fazer o papel como se fosse o servlet
-nos arquivos jsp, foi alterado os links



-Ajustando controladores

***PAsta WEB-INF não é acessivel, ou seja se as paginas jsp estao la, não é possivel acessar elas diretamente pelo navegador
é preciso ter um

-Ao inves de criar sempre um if, endpoint vai ter uma classe

-String nomedaClasse="br.com.alura.gerenciador.acao." + paramAcao;
		
		Class.forName(nomedaClasse);

-Login - cada requiscao tem um sessionId que é criado na primeira requisicao, e qnd tem uma requisicao é criado tambem um objeto HttpSession

-Utiliza o HttpSession, para guardar o usuario logado
	Usuario usuario = banco.existeUsuario(login,senha);
		if(usuario != null) {
			System.out.println("Usuario existe");
			HttpSession sessao = req.getSession();

			sessao.setAttribute("usuarioLogado", usuario);
			return "redirect:entrada?acao=ListaEmpresas";
		}

-O metodo de verificacao foi colocado dentro de entrada, assim todos as actions vai passar pelas validacoes.


-Web.xml para configurar timeout
	<session-config>
    <!-- 10 min -->
    <session-timeout>10</session-timeout>
</session-config> 

-Criacao de filtros - metodos que vao fazer validacoes,seguranca, auditoria da aplicacao, vem antes da controller ("entrada")
-classes filtros deve implementar filter
-classes filtros devem ser anotadas com webfilter("/nomeDoServLet")
-para continuar a execucao da requisicao, precisa do metodo doFilter.



--------------------------------------------
Iniciando Web services

-Criar um novo servlet 
Colocar a lib gson no web-inf

	Gson gson = new Gson();
		gson.toJson(empresas);

-Usar o response e print pra escrever esse Json pra quem chamou.
-Mas é preciso alterar o header da requisicao, pois o JSP especificava para qual tipo era a requisao, aqui não. - response.setContentType("application/json")

-Criar aplicacao cliente que vai precisar de alguns jars tambem

public class ClienteWebService {

	public static void main(String[] args) throws ClientProtocolException, IOException {
		String conteudo = 
		Request
		.Post("http://localhost:8080/gerenciador/empresas")
//	    .bodyForm(Form.form().add("username",  "vip").add("password",  "secret").build())
		.addHeader("Accept","application/xml")
	    .execute()
	    .returnContent()
	    .asString();

		System.out.println(conteudo);
	}

}

aplicacao web

@WebServlet("/empresas")
public class EmpresaService extends HttpServlet {
	private static final long serialVersionUID = 1L;

	protected void service(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		Banco banco = new Banco();
		List<Empresa> empresas = banco.getEmpresas();
		String valor = request.getHeader("Accept");
		if (valor.endsWith("xml")) {
			XStream xstream = new XStream();
			xstream.alias("empresa", Empresa.class);
			String xml = xstream.toXML(empresas);

			response.setContentType("application/xml");
			response.getWriter().print(xml);
			
		} else if (valor.endsWith("json")) {
			Gson gson = new Gson();
			String json = gson.toJson(empresas);

			response.setContentType("application/json");
			response.getWriter().print(json);
		}
		else {
			response.setContentType("application/json");
			response.getWriter().print("nada escolhido");
		}

	}

}



-----DEPLOY jetty

-Mudar o java para 1.8 no compiler
-As classes de filter, teve que criado os metodos init e destroy
-exportar o projeto para a pasta webapps do jetty
-rodar a linha java -jar start.jar

--------------------------------------------------

MAVEN


GroupID - empresa - br.com.alura
artifact id - geralmente nome do projeto
name e descricao opcional
parent project é se vai herdar de outro projeto

-Pasta resources é pra guardar arquivos de consiguracao . cfg xml, hibernate xml, application.propertiers

-transformar um projeto normal e adicionar o maven nele, é clicar no projeto- configure - convert maven project
-remover os src do build path, porque vamos adicionar um novo
-add folder - add new folder src/main/java , depois src/main/resources
-no src/test/java  e src/test/resources colocar yes em Contains test sources, e alterar a pasta de output - especificar a pasta target/test-classes
-nos diretorio de resources o excluded tem que colocar ** no exclusion pattern
-adicionar o br do main no novo pacote
-apagar a pasta lib
-apagar a pasta build


- a pasta de dependencias fica em usuario .m2
se der pau e nao resolver, deletar as dependencias da pasta

-caso de algum problema de download de dependencia, talvez seja proxy - dentro da pasta m2 - criar um XML settings e la colocar uma tag proxyes e proxy

- é possivel trabalhar com modulos e separar varios projetos, e usar o pom.xml pra se integrar tag parent



----------------------------------------------------------------

JAVA JDBC

-instalar o my sql
-linha de comando mysql line client

-Para uma aplicacao java conectar com um banco de dados, ele usa o JDBC que é uma interface, pois existem varios bancos.. o JDBC tem os métodos, os conectores 
implementam essa interface, fazendo com que a conexao seja generalizada.

-	String connectionString = 
				"jdbc:mysql://localhost/loja_virtual?useTimeZone=true?serverTimezone=UTC";
		Connection connection = DriverManager.getConnection(connectionString,"root","root");
		
		connection.close();

Ai precisa colocar o JAR do connector do banco

-o execute do objeto statement retorna booleano, se for true é pq o retorno foi uma lista ( SELECT) se for false é update, insert, delete

-Criar conexao, criar statement, criar result set, enquanto result set next, usar o getString,getInteger

-statement.execute("INSERT INTO produto (nome,descricao) VALUES ('MOUSE','MOUSE SEM FIO')"
				,Statement.RETURN_GENERATED_KEYS);

-Passando esse parametro , eu consigo recuperar com o statement getgeneratedkeys, que retorna um result set
- Depois é só passar no while,   e informar que é get int na coluna 1 

-Para saber quantas linhas foram afetadas(saber se deu certo), uso o metodo getupdatecount do objeto statemente

-Para usar parametros ao inves de criar um statement eu preparo um statemente, PreparedStatement state = connection.prepareStatemente(query), passando a query como parametro
String query = "INSERT INTO produto (nome,descricao) VALUES (?,?)";


para passar as variaveis nos parametros, eu statament.setString(1(posicao),nome), statement.setInt etc
-A query ja vai ta preparada, então eu só precisar usar execute sem passar a query de novo

----transacoes

-se fizer um metodo eu insere algo no banco, e chamar esses dois metodos e der problema no segundo
é interessante que as acoes sejam corrigidas
-cada inserte é aberta um transacao e fechada
-é interessante deixar um transacao aberta fazer tudo que tem pra ser feito depois fechar
-Para controlar tem que setar o autoCommit do objeto connection para false
-para isso é preciso dar o commit manualmente
-e se der problema, posso dar o connection.rollback()


--------pool

-pool de conexoes é a interface que vai configurar a quantidade de conexoes que pode ser estabelecida
-o pool é um driver exemplo c3p0.jar
-mas como pode ter varios, entao é feito uma camada de interface que é o data source ( o datasource esta para JDBC, assim como pool de conexao esta para mysql
-copm essa estrutura o factory nao precisa mais ir abrindo as conexoes, o data source ja deixa aberto e só seria necessario perguntar pra ele se tem conexao pra usar
-NAO DEU PRA USAR POR CAUSA DOS JAR






-----------------------

Para nao cair no erro de query+1 , usar inner join para trazer os dados e fazer uma transacao apenas









-----------------------------------JPA introducao a hibernate


-criar projeto maven
-colocar no pom , a versao do java
- colocar no pom a dependencia do banco que vai ser utilizado
- colocar no pom a dependencia do hibernate

-criar a pasta META-INF em resources e criar o arquivo persistence.xml

-Criar a tag persistence unit

-criar as tags para mapear o banco driver,url,username,password

-Os imports sao do javax, pois ai eu estou pegando da interface e nao do proprio hibernate

- alem de mapear a classe, se nao usar o hibernate tem que adicionar no persistence uma tag tb, mas o hibernate adiciona

-<properties>
			<property name="javax.persistence.jdbc.driver"
				value="com.mysql.jdbc.Driver" />

			<property name="javax.persistence.jdbc.url"
				value="jdbc:mysql://localhost:3306/loja_jpa?useTimezone=true&amp;serverTimezone=UTC" />

			<property name="javax.persistence.jdbc.user" value="root" />
			<property name="javax.persistence.jdbc.password"
				value="root" />

			<property name="hibernate.hbm2ddl.auto" value="update" />

			  <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5InnoDBDialect" />

			<property name="hibernate.show_sql" value="true" />
		</properties>


- time zone estava dando problema no mysql
-no mysql ele nao estava conseguindo criar o banco eu tinha que criar o banco na mao pelo menos



-Ao colocar um enum, tive que fazer um construtor vazio



-estados de vida - transient (é só um objeto) , managed ( agora  o jpa ta gerenciando) , detached (finalizado), merge (voltar de detachjed para managed)
OBS no merge() - o objeto deve ser outro


-LInguagem JPQL - é pra montar o select , mas ao inves de SELECT p from Produto p´
Produto ( nome da classe)  
p (apelido)


-------------------------------------------- JPA Avancacdo

em mapeamento bidirecional tem que informar que é bidirecional  senao ele cria outra tabela nada ver , no lado que tem onetomany colocar (mappedby="nomedoatributodaoutraclasse")

- quando preciso dar um select que vai voltar varias entidades, a consulta jpql precisa retornar um Object[], mas essa nao e melhor forma
-melhor criar uma nova classe que vai possuir esses atributos - sufixo da classe Vo, valueObject




-@Embeddable - é nas classes que vao compor outra classe, Um cliente tem endereco, essa classe endereco vai ter o @Embeddable, e no atributo endereco tem @Embedded , dessa forma ele nao cria outra tabela

-@Embedded

-@EmbeddedId - quando voce vai criar uma classe para criar uma chave composta (id composto) essa annotation vai em cima do atributo

muito bom usar isso para criar composto





LAZY E EAGER

todo mapeamento ToOne (manytoone ou one to one ) ele vai fazer o carregamento eager, ou seja ele vai fazer um join na tabela, mesmo se tiver buscando informacoes
ja os mapeamentos tomany ele faz o lazy, porque como é uma lista ele ja entende que pode demorar muito. Nesse caso ele só faz o join, se voce estiver buscando algo da lista

um boa pratica entao, é em todos relacionamento ToOne, colocar @ManyToOne(fetch = FetchType.Lazy)

porem isso pode trazer um problema, porque se o entity manager tiver fechado , ele nao vai conseguir trazer o dado, porque ele iria fazer outro select
nesse caso é melhor montar uma query e usar o JOIN FETCH "SELECT p FROM Produto p JOIN FETCH p.cliente WHERE p.id = :id"

- usando heranca em JPA, tem duas formas, pode criar uma tabela grandona com todas @Inheritance(strategy SINGLETABLE) ( esse atributo fica na classe mae/base)
- a outra forma é strategy e JOINED, ai cada modelo criar um tabela

-Quando mudar o ID para uma chave composta - quando for usar os metodos de find, agora nao é mais possivel passar o Long, temos que passar agora o objeto








-------------------------------------------SPRING DATA JPA

No spring data as configuracoes de JPA e banco ficam no pom e no application.properties

no Spring data a url fica assim 
spring.datasource.url=jdbc:mysql://localhost:3306/aplicacao_curso?useTimezone=true&serverTimezone=UTC

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver   // esse cj é mais atualizado pode usar nos outros



Repositorios extends e anotam com @Repository , onde for usar tem que injetar


para conseguir rodar no main em uma aplicacao springboot , é preciso implementar CommandLineRunner e ele tem o metodo runs




criar entidade, a interface repositorio que extende de um repository ( tem varios) anotar com @repository, e o service anotar com @service

o repositorio deve ser injetado no service


com o spring data, não é preciso escrever sql, se eu quiser um metodo que nao tenha no repositorio, eu preciso implementar no repositorio

@Repository assim é derived querys
public interface FuncionarioRepository extends CrudRepository<Funcionario, Integer> {
    List<Funcionario> findByNome(String nome);
}

List<Funcionario> findByNomeIsNull()

List<Funcionario> findByNomeOrderByNomeAsc(String nome);








//deve estar no repositório do funcionário
List<Funcionario> findByCargoDescricao(String descricao);


Repare que usamos findBy para depois definir o caminho no relacionamento CargoDescricao (a descrição é um atributo dentro do Cargo). O método é análogo ao JPQL abaixo:

@Query("SELECT f FROM Funcionario f JOIN f.cargo c WHERE c.descricao = :descricao") assim é JPQL
List<Funcionario> findByCargoPelaDescricao(String descricao);


Agora imagina se precisa pesquisar pela descrição mas da UnidadeTrabalho. A primeira ideia seria usar o nome findByUnidadeTrabalhosDescricao(String descricao) como discutimos.

No entanto temos o problema que o nome da entidade UnidadeTrabalho é composto de duas palavras. Para separar claramente o nome da entidade do atributo devemos usar o caracter _. Veja a assinatura do método então:

List<Funcionario> findByUnidadeTrabalhos_Descricao(String descricao);


	


assim é native query, tem que colocar o VALUE antes do select e native qyery true
	@Query(value = "SELECT * FROM funcionario f WHERE f.data_contratacao >= :salario",nativeQuery = true)
	List<Funcionario> findaSalarioMaior(BigDecimal salario);
		





----------PAGINACAO

ao inves de CrudRepository mudar para PagingAndSortingRepository

no service, esse pageble é do springframework datadomain , passo o pageable no findAll, nao retorna mais um iterable e sim um page
	private void visualizarPagina(Scanner scanner) {
		System.out.println("Qual página quer visualizar");
		Integer page = scanner.nextInt();
		
		//		Pageable pageable = PageRequest.of(page,5, Sort.unsorted());
		Pageable pageable = PageRequest.of(page,5,Sort.by(Sort.Direction.DESC, "nome"));
		Page<Funcionario> funcionarios = funcionarioRepository.findAll(pageable);
		
		System.out.println(funcionarios);
		System.out.println("Pagina atual " + funcionarios.getNumber());
		System.out.println("Total de elementos " + funcionarios.getTotalElements() );
		funcionarios.forEach(x -> System.out.println(x));
	}

Projecoes - para selecionar so os atributos que eu quero - na pratica é o DTO



ssa forma de projeção também é chamada de Interface based Projection.

Como alternativa, podemos também usar uma classe com o mesmo propósito:

public class FuncionarioDto {
    private Integer id;
    private String nome;
    private Double salario;

    //getter e setter

    //construtor recebendo os atributos 
    //na ordem da query
}






--------------------criteria api para deixar as querys dinamicas no spring data

implementar mais uma interface no repositorry JpaSpecificationExecutor

criar um package de specification e uma classe FuncionarioEspecification


public class FuncionarioSpecification {

	public static Specification<Funcionario> nome(String nome){
		return (root,criteriaQuery, criteriaBuilder) -> criteriaBuilder.like(root.get("nome"), "%"+nome+"%");
	}
}



package br.com.alura.springdata.services;

import java.util.List;
import java.util.Scanner;

import org.springframework.data.jpa.domain.Specification;

import br.com.alura.springdata.orm.Funcionario;
import br.com.alura.springdata.repositories.FuncionarioRepository;
import br.com.alura.springdata.specification.FuncionarioSpecification;

public class RelatorioFuncionarioDinamico {

	
	private final FuncionarioRepository funcionarioRepository;
	
	public RelatorioFuncionarioDinamico(FuncionarioRepository funcionarioRepository) {
		this.funcionarioRepository= funcionarioRepository;
	}
	
	public void inicial(Scanner scanner) {
		System.out.println("qual nome");
		String nome = scanner.next();
		
		List<Funcionario> funcionario = funcionarioRepository
				.findAll(Specification.where(FuncionarioSpecification.nome(nome)));
	}
}
 













--------------------------------SPRING MVC
COlocar controller na classe

colocar @GetMapping("/oi") no metodo - esse vai ser o Caminho do path da url, tem que comecar com minuscula. Se no browser a primeira colocar maiuscula nao tem problema, porque vai jogar como minuscula, mas se nao meio do caminho tiver maiuscula, ai precisa colocar maiuscula no browser

@Controller
public class HelloController {

	@GetMapping("/oi") 
	public String hello() { // Nome do método
		return "OiMundo"; // Nome do template (html)
	}
}



Para passar algo para a view , usar o Model model , model.addAtribute("nomeDaCoisa", coisa) 
ou
//	@RequestMapping("/home")
//	public ModelAndView home() {
//	    List<Pedido> pedidos = pedidoRepository.findAll();
//	    ModelAndView mv = new ModelAndView("home");
//	    mv.addObject("pedidos", pedidos);
//	    return mv; 
//	} 


th:each = "pedido : ${pedidos}"
th:text = "${pedido.nomeProduto}"
th:url = ""



***para receber as informacoes de um formulario no metodo da controler, é só colocar no parametro uma classe que tenhas os atribtutos que tenham os mesmos nomes dos names dos inputs.
essa classe para receber as informacoes sao os dtos


-Para fazer validacao de formularios, é preciso colocar a anotacao nos atributos da dto exemplo @NotBlank e na controller colocar @Valid antes dos parametros , e colocar a classe BindingResult result
essa classe , mostra se tem erros

@PostMapping("/novo")
	public String novo(@Valid RequisicaoNovoPedido requisicaoNovoPedido, BindingResult result) {
		
		if(result.hasErrors()) {
			return "pedido/formulario";
		}
		Pedido pedido = requisicaoNovoPedido.toPedido();
		
		pedidoRepository.save(pedido);
		System.out.println("Pedido salvo controller pedido");
		return "home";
	}


dentro da tag form th:object="${requisicaoNovoPedido}"

dentro das tag de input th:field="*{nomeProduto}" - é asterisco mesmo

dessa forma o thymeleaf comeca a gerenciar o formulario, e cria automaticamente  e o name do input, dessa forma quando ocorrer uma validacao, o formulario nao volta a ficar vazio, porque ele volta pro form com o mesmo objeto que tinha enviado

dessa forma vai dar excessao, porque quando ele retorna novamente para o pedido/novo , ele nao tem o objeto RequisicaoNovoPedido, entao é só passar isso no parametro


th:errors = "*{nomeProduto}" - essa tag é colocado dentro de uma div dentro do form , e no input precisa ter a class is-invalid


<form th:object="${requisicaoNovoPedido}" class="card-body" action="/pedido/novo" method="POST">
				<div class="form-group">
					<label for="nomeProduto">Produto</label>
					<input th:field="*{nomeProduto}"  class="form-control is-invalid" placeholder="Nome do Produto"/>
					<small>Informe o nome do produto</small>
					<div class="invalid-feedback" th:errors = "*{nomeProduto}">
						Erros do nome do produto
					</div>
				</div>

mas é melhor colocar a class is-invalid no th

<form th:object="${requisicaoNovoPedido}" class="card-body" action="/pedido/novo" method="POST">
				<div class="form-group">
					<label for="nomeProduto">Produto</label>
					<input th:field="*{nomeProduto}"  class="form-control" th:errorclass="is-invalid" placeholder="Nome do Produto"/>
					<small>Informe o nome do produto</small>
					<div class="invalid-feedback" th:errors = "*{nomeProduto}">
						Erros do nome do produto que vai ser substituido pela mensagem da annotation NotBlank
					</div>
				</div>


para criar mensagens personalizadas , criar um arquivo messages.properties dentro src/maiun/resources 


------

para criar templates generricos que sao usados em todas as paginas

criar um arquivo na pasta de template
dentro dele colocar o que vai ser comum

dentro da tag - th:fragment="qqnome"

na onde vai ser importado colocar th:replace="nomedoarquivo :: qqnome"


quando precisar passar parametro
base - <div th:fragment = "jumbao(parametro)" class="jumbotron mb-0">
				<h1 class="display-4" th:text="${parametro}"></h1>
			</div>

html - <div th:replace="base :: jumbao('Novo Pedido Parâmetro')"></div>




para criar um switch

<div class="container">
			<div class="card mb-3" th:each="pedido : ${pedidos}">
				<th:block th:switch="${pedido.status.name()}">
					<div th:case="'AGUARDANDO'"class="card-header alert-warning" th:text="${pedido.nomeProduto}">Nome do produto</div>
					<div th:case="'APROVADO'"class="card-header alert-success" th:text="${pedido.nomeProduto}">Nome do produto</div>
					<div th:case="'ENTREGUE'"class="card-header alert-dark" th:text="${pedido.nomeProduto}">Nome do produto</div>
				</th:block>



 para deixar a url generica
@GetMapping("/status")
	public String entregue(@PathVariable("status") String status,Model model) {
		List<Pedido> pedidos = pedidoRepository.findByStatus(status);
		model.addAttribute("pedidos", pedidos);
		return "home";
	}



th:classapend="${status} == 'entregue' ? 'active' "


formatador de data (localdate) <span th:text="${#temporals.format(pedido.dataEntrega,'dd/MMM/yyyy')}"></span>
formatador de data (caledar) <span th:text="${#calendars.format(pedido.dataEntrega,'dd/MMM/yyyy')}"></span>

formatador numero
<span th:text="${'R$' + #numbers.formatDecimal(pedido.valorNegociado,3,'POINT',2,'COMMA')}">999,99</span>


always redirect after post











------------SPRING SECURITY


	<!-- apenas necessário a partir do spring 2.3 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-validation</artifactId>
		</dependency>



outras dependencias 


<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
		
		<dependency>
			<groupId>org.thymeleaf.extras</groupId>
			<artifactId>thymeleaf-extras-springsecurity5</artifactId>
		</dependency>


spring guides








assim é primeiro, sem form de login


@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter  {

	@Override
	protected void configure(HttpSecurity http) throws Exception {
		
		http
		.authorizeRequests()
			.anyRequest().authenticated()
		.and()
			.httpBasic();
	}
	
	@Bean
	@Override
	protected UserDetailsService userDetailsService() {
		UserDetails user =
					User.withDefaultPasswordEncoder()
					.username("vicente")
					.password("vicente")
					.roles("ADM")
					.build();
		return new InMemoryUserDetailsManager(user);
	}
}

















@Configuration
@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter{

	
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
		.authorizeRequests()
			.anyRequest().authenticated()
		.and()
			.formLogin(form -> form
					.loginPage("/login")
					.permitAll()
					)
					.logout(logout -> logout.logoutUrl("/logout"));
	}
	
	@Bean
	@Override
	protected UserDetailsService userDetailsService() {
		UserDetails user =
				User.withDefaultPasswordEncoder()
				.username("vicente")
				.password("vicente")
				.roles("ADM")
				.build();
				
		return new InMemoryUserDetailsManager(user);
				
	}
}



criar a controller de login


@Controller
public class LoginController {

	@GetMapping
	@RequestMapping("/login")
	public String login() {
		return "login";
	}
}









para poder fazer login logout condicional


	<div th:fragment = "logo" class="logo-container d-flex justify-content-between mb-3 p-3">
			<span class="logo">mudi</span>
			<span class="mt-3">
				<a class="text-light" sec:authorize="!isAuthenticated()" href="/login">login</a>
				<a class="text-light" sec:authorize="isAuthenticated()" href="/logout">logout</a>
			</span>
		</div>



mas para ussar esse sec é preciso adicionar uma nova dependencia

	<dependency>
			<groupId>org.thymeleaf.extras</groupId>
			<artifactId>thymeleaf-extras-springsecurity5</artifactId>
		</dependency>





para fazer o logout coloquei a tag a dentro de um form, porque precisa ser post

<div th:fragment = "logo" class="logo-container d-flex justify-content-between mb-3 p-3">
			<span class="logo">mudi</span>
			<span class="mt-3">
				<a class="text-light" sec:authorize="!isAuthenticated()" href="/login">login</a>
				<a onclick="document.querySelector('#form-login').submit()" class="text-light" sec:authorize="isAuthenticated()" href="#">logout</a>
				<form id="form-login" th:action="@{/logout}" method="post"></form>
			</span>
		</div>





para usar realemte usuario do banco 
é preciso ter o esquema padrao 


create table users(
	username varchar(50) not null primary key,
	password varchar(500) not null,
	enabled boolean not null
);

create table authorities (
	username varchar(50) not null,
	authority varchar(50) not null,
	constraint fk_authorities_users foreign key(username) references users(username)
);
create unique index ix_auth_username on authorities (username,authority);






no websecurityconfiguration, tirar aquele usuario de memoria e fazer um novo metodo assim

lembrar de injetar  @Autowired
	DataSource dataSource;
	



@Override
	protected void configure(AuthenticationManagerBuilder auth) throws Exception {
		BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
		
		UserDetails user =
				User.builder()
				.username("vicente")
				.password(encoder.encode("vicente"))
				.roles("ADM")
				.build();
		
		auth.jdbcAuthentication()
		.dataSource(dataSource)
		.passwordEncoder(encoder)
		.withUser(user);
	}





para redirecionar para o home mudar o metodo e acrescentar o .defaultSuccessUrl("/home",true)




@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
		.authorizeRequests()
			.anyRequest().authenticated()
		.and()
			.formLogin(form -> form
					.loginPage("/login")
					.defaultSuccessUrl("/home",true)
					.permitAll()
					)
					.logout(logout -> logout.logoutUrl("/logout"));
	}



criar entidade user com os o mesmo nome que ja foi criado, e com os mesmo atributos

para conseguir pegar o nome do usuario logado, utilizar a classe Principal no parametro da controller, assim consigo utilizar o metodo getname




-----associando pedido com cliente
SecurityContextHolder.getContext().getAuthentication().getName();
alternativa ao inves da classe Principal

criar uma derivade query para buscar um user pelo username;






alteracao no form

	<form th:object="${requisicaoNovoPedido}" class="card-body" action="/pedido/novo" method="POST">
dessa forma o action fica naquela determinada url
ficaria assim localhost:8080/pedido/novo

porem as vezes pode mudar o contexto
ficaria assim localhost:8080/mudi/pedido/novo

dessa forma quebraria

para ficar dinamico colocar assim:

<form th:object="${requisicaoNovoPedido}" class="card-body" th:action="@{/pedido/novo}" method="POST">





com isso vou comecar a tomar erro 403 entao desativar o csrf



@Override
	protected void configure(HttpSecurity http) throws Exception {
		http
		.authorizeRequests()
			.anyRequest().authenticated()
		.and()
			.formLogin(form -> form
					.loginPage("/login")
					.defaultSuccessUrl("/home",true)
					.permitAll()
					)
					.logout(logout -> logout.logoutUrl("/logout"))
					.csrf().disable()
	}






para colocar uma pagina como excessao
adicionar  .antMatchers("/home/**")
			.permitAll()



http
		.authorizeRequests()
			.antMatchers("/home/**")
			.permitAll()
			.anyRequest().authenticated()
		.and()
			.formLogin(form -> form
					.loginPage("/login")
					.defaultSuccessUrl("/usuario/pedido",true)
					.permitAll()
					)
					.logout(logout -> logout.logoutUrl("/logout"))
					.csrf().disable();



para mudar o direcionamento do logout .logoutSuccessUrl("/home");



protected void configure(HttpSecurity http) throws Exception {
		http
		.authorizeRequests()
			.antMatchers("/home/**")
			.permitAll()
			.anyRequest().authenticated()
		.and()
			.formLogin(form -> form
					.loginPage("/login")
					.defaultSuccessUrl("/usuario/pedido",true)
					.permitAll()
					)
					.logout(logout -> {
						logout.logoutUrl("/logout")
						.logoutSuccessUrl("/home");
						})
					.csrf().disable();
	}






------------------------Paginacao


no repository, preciso passar um Sort sort no parametro da consulta

criar o sort onde vai chamar o metodo e depois passar no parametro

@GetMapping("")
	public String home(Model model, Principal principal) {
		
		Sort sort = Sort.by("dataEntrega").descending();
		
		List<Pedido> pedidos = pedidoRepository.findByStatus(StatusPedido.ENTREGUE,sort);
		model.addAttribute("pedidos", pedidos);
		return "home";
	}



para criar paginacao

ao inves de só passar o sort
agora eu crio uma paginacao com  - PageRequest paginacao = PageRequest.of(0, 1,sort); , onde vai ser usado o metodo 

nessa paginacao eu ja passo o sort

e passo isso no parametro , só que agora ao inves de receber um sort, agora é preciso receber um Pageable do spring boot domain







---------------CACHE

na class da aplicacao anotar com @enablecaching

e anotar o metodo do repository que vai no banco de dados com @Cacheable("nomequalquer") do spring frameworkc

















-------------------INICIANDO REST API



Criar a controller com anotacao RestController




@RestController
@RequestMapping("/api/pedidos")
public class PedidosRest {

	@Autowired
	private PedidoRepository pedidoRepository;
	
	@GetMapping("aguardando")
	public List<Pedido> getPedidosAguardandoOfertas(){
		Sort sort = Sort.by("id").descending();
		PageRequest paginacao = PageRequest.of(0, 10,sort);
		return pedidoRepository.findByStatus(StatusPedido.AGUARDANDO, paginacao);
	}
}



Faltou adicionar implementar o Seriazible nas entidades 
e nos mapeameentos utilizar as anotacoes jsonBackreference e jsonmanagedreference







----------------VUE



adicionar a tag de scrip do VUE

criar uma tag de scrip e dentro dela criar uma funcao inciar(){}

chamar essa funcao dentro do conteudo principal <body> <div onload="inciar()"></div></body>


la embaixo criar essa aplicacao

tudo que tiver nesse data, é o que vai poder ser acessado no html, como se fosse o model do thymeleaf

var app = new Vue({
  el: '#criarumadivecolocaresseid', // aqui vai ser a div principal
  data: {
    message: { pessoa: [ {"nome":"vicente","idade":20} , {"nome":"vicente2","idade":30} ] }
  }
})




loop for no html

tyhmeleaf <div class="card mb-3" th:each="pedido : ${pedidos}">
vue 	  <div class="card mb-3" v-for="pedido in pedidos">


acessar objetos/propriedades

tyhmeleaf <div class="card-header alert-dark" th:text="${pedido.nomeProduto}">Nome do produto</div> // aqui é substituido

vue 			<div class="card-header alert-dark">{{pedido.nomeProduto}}</div>



thyme <div> <a class = "form-control" th:value="${pedido.urlProduto}"  value="url do produto"> </a> </div>

vue <div> <a class = "form-control" v-bind:href="pedido.urlProduto">{{pedido.nomeProduto}}</a></div>



agora ao inves de colocar os objetos que serao consumidos hardcode


iremos fazer a aplicacao vue buscar por axios no endpoint criado


adicionar o script <script src="https://unpkg.com/axios/dist/axios.min.js"></script>


depois adicionar o mounted


var app = new Vue({
					  el: '#ofertas',
					  data: {
					    pedidos: []
					  },
					  mounted(){
						  console.log("aqui estou no mounted")
						   axios
					      .get('http://localhost:8080/api/pedidos/aguardando')
					      .then(response => (this.pedidos = response))
					  }
					  
					  
					}); 





para submit em formularios, para fazer associacao usar o v-model
<input v-model="pedido.valorNegociado" placeholder="dd/MM/yyyy"/>




para criar action de click em botao
<button  v-on:click="enviarOferta(pedido)" class="btn btn-primary mt-2">Enviar Oferta</button>

nao precisa ser submit


criar um objeto methods la no vue e associar a function


var app = new Vue({
					  el: '#ofertas',
					  data: {
					    pedidos: []
					  },
					  mounted(){
						  console.log("aqui estou no mounted")
						   axios
					      .get('http://localhost:8080/api/pedidos/aguardando')
					      .then(response => (this.pedidos = response.data))
					  },
					  methods:{
						  enviarOferta: function(pedido){
							  console.log(pedido)
						  }
					  }
					  
					  
					}); 




para enviar o post , fazer um novo axios e colocar o objeto do que vai enviar



var app = new Vue({
					  el: '#ofertas',
					  data: {
					    pedidos: []
					  },
					  mounted(){
						  console.log("aqui estou no mounted")
						   axios
					      .get('http://localhost:8080/api/pedidos/aguardando')
					      .then(response => (this.pedidos = response.data))
					  },
					  methods:{
						  enviarOferta: function(pedido){
							  axios
						      .post('http://localhost:8080/api/ofertas',{
						    	  pedidoId:pedido.id,
						    	  valor:pedido.valorNegociado,
						    	  dataDaEntrega:pedido.dataEntrega,
						    	  comentario:pedido.comentario
						    	  
						      })
						      .then(response => console.log(response));
						  }
					  }
					  
					  
					}); 



mas ainda nao vai funcionar, o rest vai receber tudo null porque precisa do @RequestBody - para preencher o objeto com o que esta vindo do body da requisicao







colocando response.data.forEach(pedido => pedido.ofertaEnviada=false) , antes de atribuir o objeto ao response.. eu consigo criar uma nova propriedade.

mounted(){
						  console.log("aqui estou no mounted")
						   axios
					      .get('http://localhost:8080/api/pedidos/aguardando')
					      .then(response => {
					    	  response.data.forEach(pedido => pedido.ofertaEnviada=false)
					    	  this.pedidos = response.data
					    	  
					      })


assim consigo maninular no front e ate usar condicionais  

v:if="pedido.ofertaEnviada"



ocorreu um erro pois estava recursivo, precisava mapear os atritubos con os jsonbackreferece e managed ou jsonignore

entidade pedido tem um usuario e dentro de usuario tem um pedido  , entao vira loop








--------validadores no beans

colocar not null no dto


@Pattern(regexp = "^\\d+(\\.\\d{2})?$")  - pattern para numeros com duas casas decimais e .
	^\d - comeca com digito

	^\d+ - comeca com digito, mas pode ser varios digitos

	\. - depois vem ponto

	\d {2} - é só duas casas dps do ponto

	(\.\d+{2})? - é porque a partir do ponto é opcional

	$ - dizer que acabou



	
	@Pattern(regexp = "\\d{2}/\\d{2}/\\d{4}$") - para data dd/mm/yyyy


colocar o @Valid no parametro da requisicao 


com isso agora comeco a receber errors no backend e e o post nao funciona
agora é preciso jogar isso para o front







pegando erros uso o catch





methods:{
						  enviarOferta: function(pedido){
							  axios
						      .post('http://localhost:8080/api/ofertas',{
						    	  pedidoId:pedido.id,
						    	  valor:pedido.valorNegociado,
						    	  dataDaEntrega:pedido.dataEntrega,
						    	  comentario:pedido.comentario
						    	  
						      })
						      .then(response => {
						    	  pedido.ofertaEnviada = true;
						    	  console.log(response);
						    	  
						      }).catch(error =>{
						    	  console.log(error.response.data.errors)
						    	  
						      });







criando um novo atributo pedido.erros vazio quando da o get




var app = new Vue({
					  el: '#ofertas',
					  data: {
					    pedidos: []
					  },
					  mounted(){
						  console.log("aqui estou no mounted")
						   axios
					      .get('http://localhost:8080/api/pedidos/aguardando')
					      .then(response => {
					    	  response.data.forEach(pedido => {
					    		  pedido.ofertaEnviada=false;
					    		  pedido.erros = {
					    				  valor:'',
					    				  dataDaEntrega:''
					    				  
					    		  }
					    	  });
					    	  this.pedidos = response.data;
					    	  console.log(this.pedidos)
					    	  
					      })
					  },






para associar cada erro no seu pedido - error.response.data.errors.forEach(error =>{
						    		  pedido.erros[error.field] = error.defaultMessage;





obs - esse erro veio na requisicao





 methods:{
						  enviarOferta: function(pedido){
							  pedido.erros = {
				    				  valor:'',
				    				  dataDaEntrega:''
				    				  
				    		  }
							  axios
						      .post('http://localhost:8080/api/ofertas',{
						    	  
						    	  pedidoId:pedido.id,
						    	  valor:pedido.valorNegociado,
						    	  dataDaEntrega:pedido.dataEntrega,
						    	  comentario:pedido.comentario
						    	  
						      })
						      .then(response => {
						    	  pedido.ofertaEnviada = true;
						    	  console.log(response);
						    	  
						      }).catch(error =>{
						    	  error.response.data.errors.forEach(error =>{
						    		  pedido.erros[error.field] = error.defaultMessage;
						    		  
						    	  })
						      });





foi preciso modificar o html  


se pedido.erros.valor exissir algo, vai renderizar a div if que tem a classe invalid-feed back

porem para poder utilizar a classe invalid-feedback
é preciso a classe  is invalid



v-bind:class="{'is-invalid' : pedido.erros.valor !==''}" - caso o pedidos.erros.valor for diferente de vazio ele vai adicionar a class is-invali

<div class="col-5">
									Valor: <input v-bind:class="{'is-invalid' : pedido.erros.valor !==''}" class="form-control"  v-model="pedido.valorNegociado" />
									<div v-if="pedido.erros.valor" class="invalid-feedback">
										{{pedido.erros.valor}}
									</div>
								</div>















--------------------interceptores

criar uma classe



herdar de HandlerInterceptorAdapter

implementar os metodos preHandle e afterCompletation

ai eu consigo fazer as coisas  exemplo calcular o tempo das requisicoes




public class InterceptadorDeAcessos extends HandlerInterceptorAdapter{

	
	public class InterceptadorDeAcessos extends HandlerInterceptorAdapter{

	private static List<Acesso> acessos = new ArrayList<>();
	
	@Override
	public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {
		Acesso acesso = new Acesso();
		acesso.path=request.getRequestURI();
		
		acesso.data=LocalDateTime.now();
		
		request.setAttribute("acesso", acesso);
		return true;
	}
	
	@Override
	public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex)
			throws Exception {
		Acesso acesso = (Acesso)request.getAttribute("acesso");
		acesso.duracao = Duration.between(acesso.data, LocalDateTime.now());
		acessos.add(acesso);
	}
	
	public static class Acesso{
		private String path;
		private LocalDateTime data;
		private Duration duracao;
		public String getPath() {
			return path;
		}
		public void setPath(String path) {
			this.path = path;
		}
		public LocalDateTime getData() {
			return data;
		}
		public void setData(LocalDateTime data) {
			this.data = data;
		}
		public Duration getDuracao() {
			return duracao;
		}
		public void setDuracao(Duration duracao) {
			this.duracao = duracao;
		}
		
		
	}
}


depois criar uma outra class ( no packgage da aplicacao) que vai herdar de Webmvcconfigurationsupport e anotar essa classe com Configuration
e ter o metodo addInterceptor

e usar

registry.addInterceptor(nomeDaClasseIntercepetor).addPathPatterns("/**");   // o /** é pra dizer que sao todos os caminhos

para poder ver, é preciso expor aquela lista que foi criada no interceptador

no caso foi criado um REST que vai mostrar aquela lista
para isso foi necessario colocar a classe Acesso como public static




comentei as classes relacionadas a intercpetores porque parou de funcionar, talvez era só trocar os lazy por eager





















-----------------------------------------------SPRING API


Criacao projeto 


na hello controller, colocou @ResponseBody em cima do metodo, pra dizer que nao quero chamar uma pagina e sim mostrar o conteudo da string, depois é substituido por RestController

**Por ser rodado dentro um main, é possivel gerar um jar e nao necessarioamente um war, isso deixa mais leve

Por baixo dos panos quem retorna o json é a biblioteca jackson, o spring boot usa por baixo dos panos

 a dependencia dev tools é pra ficar reiniciando automatico


COnverter Lista DTO com sintaxe do java 8

return TopicoDto.converter(Arrays.asList(topico,topico,topico));

public static List<TopicoDto> converter(List<Topico> topicos) {
		return topicos.stream().map(TopicoDto::new).collect(Collectors.toList());
	}



URI (Uniform Resource Identifier

REST comunicacao e stateless - nao tem estado , nao guarda informaçoes

Por padrao o spring boot usa o hibernate




**************PARA POPULAR O BANCO DE DADOS

#Essas duas configuracoes são para popular o banco de dados colocar no aplication properties

spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode: always

, foi preciso criar um arquivo chamado data.sql no main/resources com os codigos sql





Repository nao precisa de anotacao, porque é interface



	List<Topico> findByCursoNome(String nomeCurso); // Assim busca pelo nome do curso que está dentro do tópico
	List<Topico> findByTitulo(String nomeCurso);


caso dentro de topico tenha tambem um atributo nomeCurso , vai dar ambiguidade
usar entao   List<Topico> findByCurso_Nome(String nomeCurso); // Assim busca pelo nome do curso que está dentro do tópico ( relacionamento)  para nao dar ambiguidade


Se usar um nome que não é convencao, eu precisa escrever a query



****Para enviar dto para receber form, nessas classes não é boa pratica ter como atributo uma outra classe



@PostMapping
	public void cadastrar(@RequestBody TopicoForm form{
		
	}


colocar request body para receber no corpo e nao na url


para converter o form em topico, dentro da classe form

public Topico converter(CursoRepository cursoRepository) {
		Curso curso = cursoRepository.findByNome(nomeCurso);
		return new Topico(titulo, mensagem, curso);
	}




@PostMapping
	public ResponseEntity<TopicoDto> cadastrar(@RequestBody TopicoForm form, UriComponentsBuilder uriBuilder) {
		Topico topico = form.converter(cursoRepository);
		topicoRepository.save(topico);
		
		URI uri = uriBuilder.path("/topicos/{id}").buildAndExpand(topico.getId()).toUri();
		return ResponseEntity.created(uri).body(new TopicoDto(topico));
	}

Em vez de returnar void(que iria retornar 200 ou 500) o certo é retornar um codigo 201, que diz que o objeto foi criado.

para isso é preciso retornar um ResponseEntity, essa classe tem o metodo estatico created, que precisa da uma uri

essa uri eu consigo utilizando o uri builder, onde eu passo o path do objeto que foi criado junto com o id

e dentro do body preicso passar novamente o objeto em si  (new TopicoDto(topico))




no postman preciso colocar o json
no body - raw

e preciso adicionar no header o content type json


	


***********************duvida , mudei o nome do getTitulo para getTipo, e o retorno era tipo





************* precisei remover o data.sql



INSERT INTO USUARIO(nome, email, senha) VALUES('Aluno', 'aluno@email.com', '123456');

INSERT INTO CURSO(nome, categoria) VALUES('Spring Boot', 'Programação');
INSERT INTO CURSO(nome, categoria) VALUES('HTML 5', 'Front-end');

INSERT INTO TOPICO(titulo, mensagem, data_criacao, status, autor_id, curso_id) VALUES('Dúvida', 'Erro ao criar projeto', '2019-05-05 18:00:00', 'NAO_RESPONDIDO', 1, 1);
INSERT INTO TOPICO(titulo, mensagem, data_criacao, status, autor_id, curso_id) VALUES('Dúvida 2', 'Projeto não compila', '2019-05-05 19:00:00', 'NAO_RESPONDIDO', 1, 1);
INSERT INTO TOPICO(titulo, mensagem, data_criacao, status, autor_id, curso_id) VALUES('Dúvida 3', 'Tag HTML', '2019-05-05 20:00:00', 'NAO_RESPONDIDO', 1, 2);








-----------validation


		<!-- apenas necessário a partir do spring 2.3 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-validation</artifactId>
		</dependency>




adicionar as anotation na classe Form exemplo @NotNull
e colocar a anotacao valid no parametro da controller




Porem retorna um json muito grande

para fazer o tratamento, vamos criar um interceptador, que é o controller advice


anotar essa classe com @RestControllerAdvice


criar um metodo que é anotado com @ExceptionHandler(classe de exception)

@ExceptionHandler(MethodArgumentNotValidException.class)
	public void handle() {
		
	}

depois esse handler vai pegar a exception, para fazer o tratamento entao precisa passar no parametro.
@ExceptionHandler(MethodArgumentNotValidException.class)
	public void handle(MethodArgumentNotValidException exception) {
		
	}

porem ao fazer isso ele ja considera que tratou e vai retornar 200, entao precisamos forcar para retornar erro 400

@ResponseStatus(code = HttpStatus.BAD_REQUEST)
	@ExceptionHandler(MethodArgumentNotValidException.class)
	public void handle(MethodArgumentNotValidException exception) {
		
	}

para retornar vou criar uma classe para retornar a lista de erros

@ResponseStatus(code = HttpStatus.BAD_REQUEST)
	@ExceptionHandler(MethodArgumentNotValidException.class)
	public List<ErroDeFormularioDto> handle(MethodArgumentNotValidException exception) {
		
	}



public class ErroDeFormularioDto {
	
	private String campo;
	
	private String erro;

	public ErroDeFormularioDto(String campo, String erro) {

		this.campo = campo;
		this.erro = erro;
	}

	public String getCampo() {
		return campo;
	}

	public String getErro() {
		return erro;
	}
	

para pegar os campos de erros
List<FieldError> fieldErrors = exception.getBindingResult().getFieldErrors();

ai preciso percorrer essa lista, para pegar as mensagens e pra cada um criar a string mensagem

só que para ajudar pegas as mensagens em todos os idiomas, é melhor injetar nessa clase o MessageSource, com ele consigo usar o getMessage passando o locale
	String mensagem = messageSource.getMessage(x, LocaleContextHolder.getLocale());



para testar o locale em ingles, adicionar no header o accept language - en-US



---------------------recurso detlahar topico


@GetMapping("/{id}")
	public TopicoDto detalhar(@PathVariable Long id) {
		
		return null;
	}

assim ele ja identifica que o parametro id que vai vim, preciso colocar no paramentro do metodo.
porem se eu quiser chamar o parametro de outro nome, preciso especificar 

@GetMapping("/{id}")
	public TopicoDto detalhar(@PathVariable("id") Long codigo) {
		
		return null;
	}



para retornar os detalhes eu quero mais informacoes , entao vou retornar outro dto com mais atributos


@GetMapping("/{id}")
	public DetalhesTopicoDto detalhar(@PathVariable("id") Long codigo) {
		Optional<Topico> topico = topicoRepository.findById(codigo);
		return new DetalhesTopicoDto(topico.orElse(null));
		
	
	}





public class DetalhesTopicoDto {

	private Long id;
	private String titulo;
	private String mensagem;
	private LocalDateTime dataCriacao;
	
	private String autor;
	private StatusTopico status;
	private List<RespostaDto> respostas;
}


não é boa pratica retornar entidades, entao respostas vai ser outro dto.


-----------atualizar

put altera tudo
patch só algumas coisas




foi criado um novo form , para alterar somente o que eu quero


@PutMapping("/{id}")
	@Transactional
	public ResponseEntity<TopicoDto> atualizar(@PathVariable Long id, @RequestBody @Valid AtualizacaoTopicoForm form) {
		Topico topico = form.atualizar(id, topicoRepository);
		
		
//		return ResponseEntity.ok(new TopicoDto(topico));
		return ResponseEntity.ok().body(new TopicoDto(topico));


foi preciso anotar com transactional, pois nao usei o metodo save, então nao foi aberta a transacao



----validacoes not found



poderia fazer assim

//	@GetMapping("/{id}")
//	public ResponseEntity<DetalhesTopicoDto> detalhar(@PathVariable("id") Long codigo) {
//		Optional<Topico> topico = topicoRepository.findById(codigo);
//		if(topico.isPresent()) {
//			return ResponseEntity.ok(new DetalhesTopicoDto(topico.get()));
//		}
//		return ResponseEntity.notFound().build();
//	}

mas deixei assim


@GetMapping("/{id}")
	public ResponseEntity<DetalhesTopicoDto> detalhar(@PathVariable("id") Long codigo) {
		Optional<Topico> topico = topicoRepository.findById(codigo);
		return ResponseEntity.ok(new DetalhesTopicoDto(topico.get()));

	}


e criei um handler, caso der alguma excessao nosuchelement


	@ExceptionHandler(NoSuchElementException.class)
	public ResponseEntity<?> handle(NoSuchElementException exception) {
	
		return new ResponseEntity<>("Ops nada por aqui foi encontrado!",HttpStatus.NOT_FOUND);
	}
	



----------------------- Paginacao da api

EM metodos do tipo get, os parametros vem na url, entaõ é  inteeressante anotar com @RequestParam, mas dessa forma vai dizer que é obrigatorio
entao para deixar opcional @RequestParam(required = false)
nome curso opcional, pagina obrigatorio, quantidade obrigatorio

@GetMapping
	public List<TopicoDto> lista(@RequestParam(required=false)String nomeCurso,
			@RequestParam int pagina, @RequestParam int qtd) {
		if (nomeCurso == null) {
			List<Topico> topicos = topicoRepository.findAll();
			return TopicoDto.converter(topicos);
		} else {
			List<Topico> topicos = topicoRepository.findByCursoNome(nomeCurso);
			return TopicoDto.converter(topicos);
		}

	}



Preciso criar uma paginacao (Pageable) que precisa do numero da pagina e a quantidade

Pageable paginacao = PageRequest.of(pagina, qtd);


e posso passar essa paginacao no find all

topicoRepository.findAll(paginacao);


porem agora nao retorna mais uma list e sim um Page

	Page<Topico> topicos = topicoRepository.findAll(paginacao);

alterar os retornos para page


http://localhost:8080/topicos?pagina=0&qtd=1



------------ordenacao

agora não vou passar um sort no pagerequest.of

e sim um direction e string properties



@GetMapping
	public Page<TopicoDto> lista(@RequestParam(required=false)String nomeCurso,
			@RequestParam int pagina, 
			@RequestParam int qtd,
			@RequestParam String ordenacao) {
		
		Pageable paginacao = PageRequest.of(pagina, qtd,Direction.ASC, ordenacao);
		
		if (nomeCurso == null) {
			Page<Topico> topicos = topicoRepository.findAll(paginacao);
			return TopicoDto.converter(topicos);
		} else {
			Page<Topico> topicos = topicoRepository.findByCursoNome(nomeCurso,paginacao);
			return TopicoDto.converter(topicos);
		}

	}




Mas para não precisar receber todos os parametros na url, é melhor ja receber um objeto do tipo Pageble nos parametros

@GetMapping
	public Page<TopicoDto> lista(@RequestParam(required=false)String nomeCurso,
			Pageable paginacao) {
		
		
		
		if (nomeCurso == null) {
			Page<Topico> topicos = topicoRepository.findAll(paginacao);
			return TopicoDto.converter(topicos);
		} else {
			Page<Topico> topicos = topicoRepository.findByCursoNome(nomeCurso,paginacao);
			return TopicoDto.converter(topicos);
		}

	}


mas ai preciso ativar o modulo na classe mains


@EnableSpringDataWebSupport



@SpringBootApplication
@EnableSpringDataWebSupport
public class ForumApplication {

	public static void main(String[] args) {
		SpringApplication.run(ForumApplication.class, args);
	}

}


Agora na requisicao eu preciso passar os parametros, mas ingles

http://localhost:8080/topicos?page=0&size=3&sort=id,desc
posso ter varios sorts


para configurar parametros default

@PageableDefault(sort = "id", direction= Direction.DESC)


-------------CACHE

adicionar nova dependencia

<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>

em producao tb é preciso colocar a dependencia de qual provedor de cache ele vai utilziar

mas em dev, ele usa o padrao de memoria


ativar na classe main


@EnableCaching
public class ForumApplication {


no método da controler que quero utilizar cache anotar com 
@Cacheable(value="qqNome")


o cache é pra cada variacao de parametro da url


-----Invalidar cache

Assim que houver uma insercao,delecao ou alteracao

eu preciso avisar para limpar os caches

entao nos metodos de post, put, delete anoto com @CacheEvict(value="oNomeQueColoqueiNoCacheable", allEntries=true)

@PostMapping
	@Transactional
	@CacheEvict(value="listaDeTopicos", allEntries = true)
	public ResponseEntity<TopicoDto> cadastrar(@RequestBody @Valid TopicoForm form, UriComponentsBuilder uriBuilder) {
		Topico topico = form.converter(cursoRepository);
		topicoRepository.save(topico);

		URI uri = uriBuilder.path("/topicos/{id}").buildAndExpand(topico.getId()).toUri();
		return ResponseEntity.created(uri).body(new TopicoDto(topico));
	}


boa pratica é utilizar cache em consultas que geralmente nao vai mudar

------------------Security



criar classe e colocar anotacoes e extender d eoutra classe

@EnableWebSecurity
@Configuration
public class SecurityConfigurations extends WebSecurityConfigurerAdapter {

}

com isso ja ficar sem autorizacao para acessar




tem que sobreescrer os 3 metodos configure


configure(AuthenticationManagerBuilder auth) - parte de autenticacao

configure(HttpSecurity http) - parte de autorizacao

configure(WebSecurity web) - parte de arquivos estaticos - css imagens etc





@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.authorizeRequests()
		.antMatchers("/topicos").permitAll()
	}

assim eu liberaria tudo



@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.authorizeRequests()
		.antMatchers(HttpMethod.GET,"/topicos").permitAll()
	}

assim só o get



.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
assim só o get e algum parametro - porque nao poderia ser "/topico/{id}"



.anyRequest().authenticated();
e com isso as outras precisa estar autenticado


--------autenticacao

A classe/edntidade que vai ser usado para fazer a autenticacao precisa implementar UserDetails

implementar os metodos

no getPassword mudar os retornos
restante retornar true




@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		// TODO Auto-generated method stub
		return null;
	}


nesse metodo é pra ver os perfis, mudar para:

@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		// TODO Auto-generated method stub
		return this.perfis
	}

criar essa classe que precisa ter dois atributos id, e nome (admin,usuario)

e precisa implementar GrantedAutority, adicionar o metodo  e mudar para retornar o nome do perfil

@Override
	public String getAuthority() {
		// TODO Auto-generated method stub
		return this.nome;
	}


o atributo List de perfis é many to many


Por padrao na JPA, quando for to many, o carregamento é lazy, mas mudar para eager


la no configuracao colocar 	.and().formLogin();


	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.authorizeRequests()
		.antMatchers(HttpMethod.GET,"/topicos").permitAll()
		.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
		.anyRequest().authenticated()
		.and().formLogin();
	} 


com isso ja é possivel ver no navegador o endpoint só /, não esta acessivel ai vai aparecer o form


---------autenticacao


auth.userDetailsService(autenticacaoService) - preciso criar uma classe que vai ser responsavel por criar a logica


essa classe vai ser uma service e precisa implementar userDetaisService

o metodo dessa implementacao , faz a busca pelo username passado. 
a questao da senha ele ja faz automatico em memoria

criar um repositorio para usuario que vai buscar esse usuario


@Repository
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

	
	Optional<Usuario> findByEmail(String email);
}


a classe de service fica assim depois

@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		
		 Optional<Usuario>usuario = usuarioRepository .findByEmail(username);
		if(usuario.isPresent()) {
			return usuario.get();
		}
		else {
			throw new UsernameNotFoundException("Dados Inválido");
		}
	}

e a classe de configuracao


	//Configuração de autenticação
	@Override
	protected void configure(AuthenticationManagerBuilder auth) throws Exception {
		auth.userDetailsService(autenticacaoService);
	}


Ja tem um usuario no banco mas a senha nao ta criptografada entao 
preciso passar um encoder 

md5 e  sha 2 nao é mais seguro



como o usuario ja estava criado com 123456 , criou um metodo mais na propria classe config, só para gerar um hash para esse senha


public static void main (String[] args) {
		System.out.println(new BCryptPasswordEncoder().encode("123456"));
	}

e substitui no banco






---------------------- jwt

no modelo rest nao é pratica guardar a sessao porque tem que ser stateless
então agora o usuario vai enviar um token a cada requisicao


adicionar a dependencia

	<dependency>
			<groupId>io.jsonwebtoken</groupId>
			<artifactId>jjwt</artifactId>
			<version>0.9.1</version>
		</dependency>





//Configuração de autorização com token
		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http.authorizeRequests()
			.antMatchers(HttpMethod.GET,"/topicos").permitAll()
			.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
			.anyRequest().authenticated()
			.and().csrf().disable()
			.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
		}

só que dessa forma nós perdemos o login, e perdemos toda aquela controller que cuidava da autenticacao
entao tem que criar outra na mao


foi criado a classe de controller que vai ser responsavel por receber os dados de login, e gerar o token.


@RestController
@RequestMapping("/auth")
public class AutenticacaoController {
	
	@PostMapping
	public ResponseEntity<?>autentica(@RequestBody @Valid LoginForm loginForm){
		System.out.println(loginForm.getEmail());
		System.out.println(loginForm.getSenha());
		return ResponseEntity.ok().build();
	}

}



public class LoginForm {

	private String email;
	private String senha;
	
	
	public String getEmail() {
		return email;
	}
	public String getSenha() {
		return senha;
	}
	public void setEmail(String email) {
		this.email = email;
	}
	public void setSenha(String senha) {
		this.senha = senha;
	}
	
	
}

na controller de autenticacao, e preciso injetar uma classe AuthenticationManager


@Autowired
	private AuthenticationManager authenticationManager;

*******************porém por algum motivo essa classe nao consegue ser injetada, então é preciso sobrescrever um metodo la na classe de configuracao


@Override
	@Bean
	protected AuthenticationManager authenticationManager() throws Exception {
	
		return super.authenticationManager();
	}

e anotar com @Bean



na controller preciso passar os dados do login do metodo autenticate, porem esses dados precisam estar em uma classe especial UsernamePasswordAuthenticationToken

entao foi criado um converter dentro da classe form.


@PostMapping
	public ResponseEntity<?>autentica(@RequestBody @Valid LoginForm loginForm){
	
		UsernamePasswordAuthenticationToken dadosLogin = loginForm.converter();
		Authentication authentication = authenticationManager.authenticate(dadosLogin);
		return ResponseEntity.ok().build();
	}


public UsernamePasswordAuthenticationToken converter() {
		return new UsernamePasswordAuthenticationToken(this.email, this.senha);
	}




colocar dentro de try


@PostMapping
	public ResponseEntity<?>autentica(@RequestBody @Valid LoginForm loginForm){
	
		UsernamePasswordAuthenticationToken dadosLogin = loginForm.converter();
		try {
			Authentication authentication = authenticationManager.authenticate(dadosLogin);
			return ResponseEntity.ok().build();
		}
		catch (AuthenticationException e) {
			return ResponseEntity.badRequest().build();
		}
	
	
	}

-------------criacao do token

na controller criarr um service de token, e criar um metodo gerarToken que precisa de um authentication

injetar esse service, cuidado pois existe uma classe com o mesmo nome do springsecurity, entao criei a classe com outro nome



public class AutenticacaoController {
	
	@Autowired
	private AuthenticationManager authenticationManager;
	
	private MeuTokenService tokenService;
	
	@PostMapping
	public ResponseEntity<?>autentica(@RequestBody @Valid LoginForm loginForm){
	
		UsernamePasswordAuthenticationToken dadosLogin = loginForm.converter();
		try {
			Authentication authentication = authenticationManager.authenticate(dadosLogin);
			String token = tokenService.gerarToken(authentication);
			return ResponseEntity.ok().build();
		}
		catch (AuthenticationException e) {
			return ResponseEntity.badRequest().build();
		}
	
	
	}


no service



@Service
public class MeuTokenService {

	public String gerarToker(Authentication authentication) {
	
		Usuario logado = (Usuario)authentication.getPrincipal();
		Date hoje = new Date();
		return Jwts.builder()
				.setIssuer("API FORUM ALURA")
				.setSubject(logado.getId().toString())
				.setIssuedAt(hoje).toString();
	}
	
	
}


set issuer é quem gerou o token
set subject é quem é o usuario do token
set issuedat é a data que foi gerado






set expiracao é a data que vai expirar, poderia colocar a data hoje mais alguns minutos mas vamos pegar a data do application.properties




forum.jwt.secret = 
forum.jwt.expiration = 86400000

para pegar e injetar propriedades do application.properties é preciso anotar com value, pois não é algo do spring


@Value("${forum.jwt.expiration}")
	private String expiration;


Date dataExpiracao = new Date(hoje.getTime() + expiration);




public String gerarToker(Authentication authentication) {
	
		Usuario logado = (Usuario)authentication.getPrincipal();
		Date hoje = new Date();
		Date dataExpiracao = new Date(hoje.getTime() + expiration);
		return Jwts.builder()
				.setIssuer("API FORUM ALURA")
				.setSubject(logado.getId().toString())
				.setIssuedAt(hoje)
				.setExpiration(dataExpiracao)
	}




.signWith(SignatureAlgorithm.HS256, secret)
				.compact();


esse secret é a senha que vou colocar la no appplication.properties  - precisa ser maior que 10 caracteres
e o signature é o tipo de criptografia que todo token precisa ter
e compact pra fazer o processo


--------------------------
agora preciso devolver esse token 
utilizando o mesmo padrao dto

junto com o token é preciso passar o tipo de authenticacao, no caso bearer, tem o basic, digit


criar essa classe


public class TokenDto {

	private String token;
	private String tipo;
	
	
	public TokenDto(String token, String tipo) {

		this.token = token;
		this.tipo = tipo;
	}


	public String getToken() {
		return token;
	}


	public String getTipo() {
		return tipo;
	}
	

	
}

dto precisa dos get

***********nas proximas requisicoes vai precisar mandar um header na requisicao - que é o autorization, que precisa do token e do tipo (bearer)

esse token que foi retornado o front precisa guardar, seja em memoria, em um cookie

nas proximas requisicoes que precisa estar autenticado, é preciso adicionar o header autorization e no value colocar Bearer codigodotoken



essa logica de verificar o token nas proximas requisicoes, tem que ser antes das controller, entao é criado uma classe filtro que extender deOncePerRequestFilter 
(uma vez a cada requisicao)



public class AutenticacaoViaTokenFilter extends OncePerRequestFilter {

	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
			throws ServletException, IOException {
		
		String token = recuperarToken(request);
		filterChain.doFilter(request, response);
	}
	
	private String recuperarToken(HttpServletRequest request) {
		String token = request.getHeader("Authorization");
		
		if(token == null || token.isEmpty() || !token.startsWith("Bearer ")) {
			return null;
		}
		return token.substring(7,token.length());
	}

}
}

agora eu preciso registrar esse filtro, mas nao é por anotacao e sim la na classe configure de autorizacao
porem eu nao posso só adicionar um filtro, porque ja tem o filtro padrao de autenticacao
entao preciso usar o addFilterBefore  



	 	//Configuração de autorização com token
		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http.authorizeRequests()
			.antMatchers(HttpMethod.GET,"/topicos").permitAll()
			.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
			.antMatchers(HttpMethod.POST,"/auth").permitAll()
			.anyRequest().authenticated()
			.and().csrf().disable()
			.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
			.and().addFilterBefore(new AutenticacaoViaTokenFilter() , UsernamePasswordAuthenticationFilter.class);


--------- validar token

agora vou criar um metodo no tokenService para validar o token essa validacao é feita com a biblioteca jjwt

public class AutenticacaoViaTokenFilter extends OncePerRequestFilter {

	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
			throws ServletException, IOException {
		
		String token = recuperarToken(request);
		System.out.println("Token no filtro " + token);
		
		boolean valido = tokenService.isTokenValido(token);
		filterChain.doFilter(request, response);
	}


porem nessa classe de filtro eu nao consigo injetar o service com autowired, entao preciso passar no construtor


public class AutenticacaoViaTokenFilter extends OncePerRequestFilter {

	private MeuTokenService tokenService;
	
	public AutenticacaoViaTokenFilter(MeuTokenService meuTokenService) {
		this.tokenService = meuTokenService;
	}
	
	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
			throws ServletException, IOException {
		
		String token = recuperarToken(request);
		System.out.println("Token no filtro " + token);
		
		boolean valido = tokenService.isTokenValido(token);
		filterChain.doFilter(request, response);
	}



la na classe securityCOnfigurattion, eu preciso passar o service na instanciacao do filtro


@EnableWebSecurity
@Configuration
public class SecurityConfigurations extends WebSecurityConfigurerAdapter {
	
	@Autowired
	private AutenticacaoService autenticacaoService;
	
	@Autowired
	private MeuTokenService tokenService;


//Configuração de autorização com token
		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http.authorizeRequests()
			.antMatchers(HttpMethod.GET,"/topicos").permitAll()
			.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
			.antMatchers(HttpMethod.POST,"/auth").permitAll()
			.anyRequest().authenticated()
			.and().csrf().disable()
			.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
			.and().addFilterBefore(new AutenticacaoViaTokenFilter(tokenService) , UsernamePasswordAuthenticationFilter.class);
		}



na classe token service


public boolean isTokenValido(String token) {
		try {
			Jwts.parser()
			.setSigningKey(this.secret)
			.parseClaimsJws(token);
			return true;
		}
		catch (Exception e) {
			return false;
		}
		
	}

se o metodo final parseClaimsJws der bigode, ele ja vai dar uma exception



-----Agora bloquear ou permitir as requisicoes dependendo se tiver valido ou nao o token


criar um metodo private no token filter

que vai autenticar

para autenticar precisa setar a authentication


private void autenticarCliente(String token) {
		
		SecurityContextHolder.getContext().setAuthentication(authentication);
	}

para ter essa authentication eu uso a classe UsernamePasswordAuthenticationToken , onde eu preciso passar o usuario, as credenciais(que pode ser null porque ele ja logou), e os perfis


	private void autenticarCliente(String token) {
		UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(usuario,null, token, usuario.getAuthorities())
		SecurityContextHolder.getContext().setAuthentication(authentication);
	}


e para ter esse usuario eu preciso buscar ele
posso pegar o id do usuario pelo token, e depois buscar no repository;


private void autenticarCliente(String token) {
		Long idUsuario = tokenService.getIdUsuario(token);
		UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(usuario,null, usuario.getAuthorities())
		SecurityContextHolder.getContext().setAuthentication(authentication);
	}



o metodo  tokenService.getIdUsuario(token);

public Long getIdUsuario(String token) {
		Claims claims = Jwts.parser().setSigningKey(this.secret).parseClaimsJws(token).getBody();
		return Long.parseLong(claims.getSubject());
	}


no final




private void autenticarCliente(String token) {
		Long idUsuario = tokenService.getIdUsuario(token);
		Usuario usuario = usuarioRepository.findById(idUsuario).get();
		
		
		UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(usuario,null, usuario.getAuthorities());
		SecurityContextHolder.getContext().setAuthentication(authentication);
	}








Para enviar o token JWT na requisição, é necessário adicionar o cabeçalho Authorization, passando como valor Bearer token;
Para criar um filtro no Spring, devemos criar uma classe que herda da classe OncePerRequestFilter;
Para recuperar o token JWT da requisição no filter, devemos chamar o método request.getHeader("Authorization");
Para habilitar o filtro no Spring Security, devemos chamar o método and().addFilterBefore(new AutenticacaoViaTokenFilter(), UsernamePasswordAuthenticationFilter.class);
Para indicar ao Spring Security que o cliente está autenticado, devemos utilizar a classe SecurityContextHolder, chamando o método SecurityContextHolder.getContext().setAuthentication(authentication).





-----------------------Monitoramento com spring boot actuator
#A partir da vers�o 2.6 do Spring Boot houve uma mudan�a que impacta na utilizacao do Springfox Swagger, causando uma exception ao rodar o projeto. � necess�rio adicionar a seguinte propriedade no arquivo application.properties para que o projeto funcione sem problemas:
spring.mvc.pathmatch.matching-strategy=ant_path_matcher 

adicionar a dependencia

<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>


adicionar a excessao para ser liberado no endpoint



depois adicionar configuracoes no application.properties

# actuator
management.endpoint.health.show-details=always
management.endpoints.web.exposure.include=* 
info.app.name=@project.name@
info.app.description=@project.description@
info.app.version=@project.version@
info.app.encoding=@project.build.sourceEncoding@
info.app.java.version=@java.version@


nas versoes mais nova adicionar tambem

management.info.env.enabled=true


com isso posso consumir o endpoint /actuator
e varios outros



******conhecendo o spring boot admin que é uma aplicacao web api que consome os endpoint /actuator


criar um novo projeto maven, que precisa da dependencia web


adicionar a dependencia

<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-server</artifactId>
    <version>2.4.3</version>
</dependency>


e na classe main anotar com


@Configuration
@EnableAutoConfiguration
@EnableAdminServer
public class SpringBootAdminApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootAdminApplication.class, args);
    }
}

***pode tirar a anotacao spring boot aplicaction


com isso ja consigo rodar esse monitoramento e acessar

http://localhost:8080/

mas mudar  a porta

no application.properties server.port = 8081 



no projeto que vai ser monitorado precisa da depencencia client

<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
    <version>2.4.3</version>
</dependency>



e colocar mais essas duas no application.properties do client

spring.boot.admin.client.url=http://localhost:8081
management.endpoints.web.exposure.include=*   // essa aqui ja tinha , quando estava configurando o actuator

só acessao localhost 8081






Para adicionar o Spring Boot Actuator no projeto, devemos adicioná-lo como uma dependência no arquivo pom.xml;
Para acessar as informações disponibilizadas pelo Actuator, devemos entrar no endereço http://localhost:8080/actuator;
Para liberar acesso ao Actuator no Spring Security, devemos chamar o método .antMatchers(HttpMethod.GET, "/actuator/**");
Para que o Actuator exponha mais informações sobre a API, devemos adicionar as propriedades management.endpoint.health.show-details=always e management.endpoints.web.exposure.include=* no arquivo application.properties;
Para utilizar o Spring Boot Admin, devemos criar um projeto Spring Boot e adicionar nele os módulos spring-boot-starter-web e spring-boot-admin-server;
Para trocar a porta na qual o servidor do Spring Boot Admin rodará, devemos adicionar a propriedade server.port=8081 no arquivo application.properties;
Para o Spring Boot Admin conseguir monitorar a nossa API, devemos adicionar no projeto da API o módulo spring-boot-admin-client e também adicionar a propriedade spring.boot.admin.client.url=http://localhost:8081 no arquivo application.properties;
Para acessar a interface gráfica do Spring Boot Admin, devemos entrar no endereço http://localhost:8081.




-----------adicionando documentacao com swagger *** melhor usar spring docs pq nao conflita com actuator

utilizar o spring fox pra ajudar a criar a documentacao com swagger
spring fox, nao é do spring, é igual o spring admin



adicionar a dependencia

<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger2</artifactId>
			<version>2.9.2</version>
		</dependency>


e essa

<dependency>
			<groupId>io.springfox</groupId>
			<artifactId>springfox-swagger-ui</artifactId>
			<version>2.9.2</version>
		</dependency>



e anotar na classe principal @EnableSwagger2

@SpringBootApplication
@EnableSpringDataWebSupport
@EnableCaching
@EnableSwagger2
public class ForumApplication {

	public static void main(String[] args) {
		SpringApplication.run(ForumApplication.class, args);
	}


criar uma classe que vai ter as configuracoes com anotacao @Configuration





@Configuration
public class SwaggerConfigurations {

	
	@Bean
	public Docket forumApi() {
		return new Docket(DocumentationType.SWAGGER_2)
				.select()
				.apis(RequestHandlerSelectors.basePackage("br.com.alura.forum"))
				.paths(PathSelectors.ant("/**"))
				.build()
				.ignoredParameterTypes(Usuario.class);
		
	}
}





A partir da versão 2.6 do Spring Boot houve uma mudança que impacta na utilização do Springfox Swagger, causando uma exception ao rodar o projeto. É necessário adicionar a seguinte propriedade no arquivo application.properties para que o projeto funcione sem problemas:

spring.mvc.pathmatch.matching-strategy=ant_path_matcher


Obs: Essa solução é incompatível com o módulo do Actuator, sendo que ao adicionar o actuator no projeto, o mesmo erro voltará a ocorrer. Para utilizar o Actuator em conjunto com o Springfox Swagger será necessário então realizar o downgrade do Spring Boot para alguma versão anterior à versão 2.6.



http://localhost:8080/swagger-ui-html
*********************CORRECAO BUGSSS 
Removi a dependencia do actuator para poder funcionar







preciso liberar o endpoint, mas agora ajudar no metodo que tem o websecurity



//Configuração de arquivos estáticos - imagens, css
	@Override
	public void configure(WebSecurity web) throws Exception {
		web.ignoring().antMatchers("/**.html","/v2/api-doc","/webjars/**","configuration/**","swagger-resources/**");
	}



para funcionar adicionei esse

.and().headers().frameOptions().sameOrigin()




//Configuração de autorização com token
		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http.authorizeRequests()
			.antMatchers(HttpMethod.GET,"/topicos").permitAll()
			.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
			.antMatchers(HttpMethod.POST,"/auth").permitAll()
			.antMatchers(HttpMethod.GET,"/actuator/**").permitAll()
			.anyRequest().authenticated()
			.and().csrf().disable()
			.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
			.and().headers().frameOptions().sameOrigin()
			.and().addFilterBefore(new AutenticacaoViaTokenFilter(tokenService,usuarioRepository) , UsernamePasswordAuthenticationFilter.class);
		}



e mudei para esse





//Configuração de arquivos estáticos - imagens, css
	@Override
	public void configure(WebSecurity web) throws Exception {
//		web.ignoring().antMatchers("/**.html","/v2/api-doc","/webjars/**","configuration/**","swagger-resources/**");
		
		 web.ignoring()
	      .antMatchers(
	        "/v2/api-docs",
	        "/swagger-resources/**",
	        "/swagger-ui.html**",
	        "/webjars/**");
	}




e adicionei  esse no apllication.properties


#A partir da versão 2.6 do Spring Boot houve uma mudança que impacta na utilização do Springfox Swagger, causando uma exception ao rodar o projeto. É necessário adicionar a seguinte propriedade no arquivo application.properties para que o projeto funcione sem problemas:
spring.mvc.pathmatch.matching-strategy=ant_path_matcher 



---------------------------------
para conseguir mandar o token no swagger adicionar mais algumas configuracoes na classe de configuracao do swagger


.globalOperationParameters(Arrays.asList(
						new ParameterBuilder()
						.name("Authorization")
						.description("Header para token JWT")
						.modelRef(new ModelRef("string"))
						.parameterType("header")
						.required(false)
						.build()));



@Bean
	public Docket forumApi() {
		return new Docket(DocumentationType.SWAGGER_2)
				.select()
				.apis(RequestHandlerSelectors.basePackage("br.com.alura.forum"))
				.paths(PathSelectors.ant("/**"))
				.build()
				.ignoredParameterTypes(Usuario.class)
				.globalOperationParameters(Arrays.asList(
						new ParameterBuilder()
						.name("Authorization")
						.description("Header para token JWT")
						.modelRef(new ModelRef("string"))
						.parameterType("header")
						.required(false)
						.build()));
		
	}





Para documentar a nossa API Rest, podemos utilizar o Swagger, com o módulo SpringFox Swagger;
Para utilizar o SpringFox Swagger na API, devemos adicionar suas dependências no arquivo pom.xml;
Para habilitar o Swagger na API, devemos adicionar a anotação @EnableSwagger2 na classe ForumApplication;
As configurações do Swagger devem ser feitas criando-se uma classe chamada SwaggerConfigurations e adicionando nela a anotação @Configuration;
Para configurar quais endpoints e pacotes da API o Swagger deve gerar a documentação, devemos criar um método anotado com @Bean, que devolve um objeto do tipo Docket;
Para acessar a documentação da API, devemos entrar no endereço http://localhost:8080/swagger-ui.html;
Para liberar acesso ao Swagger no Spring Security, devemos chamar o seguinte método web.ignoring().antMatchers("/**.html", "/v2/api-docs", "/webjars/**", "/configuration/**", "/swagger-resources/**"), dentro do método void configure(WebSecurity web), que está na classe SecurityConfigurations.




------------------Spring Boot e Teste: Profiles, Testes e Deploy



--------------autorizacao com roles


para restringir baseado em roles
adicionar
	.antMatchers(HttpMethod.DELETE,"/topicos/*").hasRole("MODERADOR")

//Configuração de autorização com token
		@Override
		protected void configure(HttpSecurity http) throws Exception {
			http.authorizeRequests()
			.antMatchers(HttpMethod.GET,"/topicos").permitAll()
			.antMatchers(HttpMethod.GET,"/topico/*").permitAll()
			.antMatchers(HttpMethod.POST,"/auth").permitAll()
			.antMatchers(HttpMethod.GET,"/actuator/**").permitAll()
			.antMatchers(HttpMethod.DELETE,"/topicos/*").hasRole("MODERADOR")
			.anyRequest().authenticated()
			.and().csrf().disable()
			.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
			.and().headers().frameOptions().sameOrigin()
			.and().addFilterBefore(new AutenticacaoViaTokenFilter(tokenService,usuarioRepository) , UsernamePasswordAuthenticationFilter.class);
		}



foi criado perfis no banco de dados
insert into perfil (nome) values ('ROLE_ALUNO')
precisa ter esse prefixo role na tabela perfil

e adicionei os perfis na tabela de relacao
insert into usuario_perfis (usuario_id, perfis_id) values (2,1)
insert into usuario_perfis (usuario_id, perfis_id) values (1,2)

estava dando problema pois o metodo getperfis na classe usuario estava retornando null

------------- como fazer configuracoes para dev e prod

desabilitar a protecao nos endpoints enquanto estou em dev

copiar a classe de configuration de seguracao
e anotar com @Profile("nomedoprofile")


EnableWebSecurity
@Configuration
@Profile("dev")
public class DevSecurityConfigurations extends WebSecurityConfigurerAdapter {
	
	@Autowired
	private AutenticacaoService autenticacaoService;
	
	@Autowired


e anotar tb na classe de configuracao original e colocar prod é




anotar tambem a controller de autenticacao e colocar prod

uma das formas de setar qual é  o profile é:


*************ativar profile
***************lado direito no projeto > run as > run configurations > java aplication > nome do aplication > arguments > em vm arguments -Dspring.profiles.active=dev


com isso na classe de configuracao dev eu posso deletar as configuracoes de autenticacao




/Assim eu nao preciso de autenticacao no ambiente dev
@EnableWebSecurity
@Configuration
@Profile("dev")
public class DevSecurityConfigurations extends WebSecurityConfigurerAdapter {

	// Configuração de autorização com token
	@Override
	protected void configure(HttpSecurity http) throws Exception {
		http.authorizeRequests()
		.antMatchers("/**").permitAll()
		.and().csrf().disable();
				
	}





-----Testes automatizados com Spring Boot


@RunWith(SpringRunner.class)
@SpringBootTest
class ForumApplicationTests {

	@Test
	public void contextLoads() {
		Assert.assertTrue(true);
	}

}


e precisei adicionar a dependencia do junit na mao




para criar testes de outras classes, lado direito new , junit , junit case


o importo do @Test tem que ser do import org.unit.jupiter.api.test




@RunWith(SpringRunner.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class CursoRepositoryTest {

	@Autowired
	private CursoRepository repository;
	
	@Test
	public void deveriaCarregarUmCursoAoBuscarPeloSeuNome() {
		String nomeCurso = "HTML 5";
		Curso curso = repository.findByNome(nomeCurso);
		
		Assert.assertNotNull(curso);
		Assert.assertEquals(nomeCurso, curso.getNome());
	}

}
 
para testar a classe repository com o mysql precisei adicionar a anotacao @AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)




Para fazer os testes é interessante usar um banco diferente do que é usado normalmente
é possivel ter 2 application.properties  - application-test.properties


#Caso tiver um data.sql ele não vai popular
spring.datasource.initialization-mode=never 

para dizer que a classe de teste deve usar esse outro Profile e usar o application-test.properties, e com isso utilizar o outro banco

usar a anotacao na classe de teste com @ActiveProfiles("nomedoprofile") @ActiveProfiles("test") 

porem esse banco agora nao vai estar populado
para fazer os testes é necessario criar os dados que deseja , e usar um Test entity manager para fazer as operacoes






@RunWith(SpringRunner.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@ActiveProfiles("test")
class CursoRepositoryTest {

	@Autowired
	private CursoRepository repository;
	
	@Autowired
	private TestEntityManager em;
	
	

	@Test
	public void deveriaCarregarUmCursoAoBuscarPeloSeuNome() {
		String nomeCurso = "HTML 5";
		Curso html5 = new Curso();
		html5.setNome(nomeCurso);
		html5.setCategoria("Programação");
	

		em.persist(html5);
		
		
		Curso curso = repository.findByNome(nomeCurso);
		Assert.assertNotNull(curso);
		Assert.assertEquals(nomeCurso, curso.getNome());
	}
	
	@Test
	public void naoDeveriaCarregarUmCursoCujoNomeNaoEstejaCadastrado() {
		String nomeCurso = "JPA";
		Curso curso = repository.findByNome(nomeCurso);
		Assert.assertNull(curso);
	}

}






------testando controller agora ao criar o testcase coloquei junit4 mas deu errado tem que usar o jupiter

essa classe vai testar o controler autenticar, só que essa controller ja esta anotado com o profile de "prod"
então vai dar conflito com o Profiles("test"), mas no @Profile eu posso passar mais de um entao alterar




@RestController
@RequestMapping("/auth")
@Profile(value = {"prod","test"})
public class AutenticacaoController {
	
	@Autowired
	private AuthenticationManager authenticationManager;
	
	@Autowired
	private MeuTokenService tokenService;




@Profile(value = {"prod","test"})
public class SecurityConfigurations extends WebSecurityConfigurerAdapter {
	
	@Autowired
	private AutenticacaoService autenticacaoService;
	
	@Autowired





@RunWith(SpringRunner.class)
@SpringBootTest
@ActiveProfiles("tes t")
public class AutenticacaoControllerTest {

	@Test
	public void test() {
		fail("Not yet implemented");
	}

}

o certo era anotar com MVCTest , mas como chama outras classes, utilizar o springbootteste mesmo


para testar um controller a gente injeta um MockMvc - que é como se fosse um simulador da controller

como nao anotou a classe com o MVC, então agora precisa anotar com @AutoConfigureMockMvc





@RunWith(SpringRunner.class)
@SpringBootTest
@ActiveProfiles("test")
@AutoConfigureMockMvc
public class AutenticacaoControllerTest {
	
	@Autowired
	private MockMvc mockMvc;

	@Test
	public void deveriaDevolver400CasoDadosDeAutenticacaoEstejamIncorretos() throws Exception {
		URI uri = new URI("/auth");
		
		String json= "{\"email\":\"invalido@email.com\", \"senha\":\"invalida\"}";
		
		mockMvc
		.perform(MockMvcRequestBuilders
				.post(uri)
				.content(json)
				.contentType(MediaType.APPLICATION_JSON))
		.andExpect(MockMvcResultMatchers
					.status()
					.is(400));
					
	}









---------------FAZENDO O DEPLOY

para buildar clicar no projeto e la em cima build...

colocar clean e package no goals

depois de buildado vai pra pasta target

depois disso só executar o jar

-----------
criar outro apllictation.properties para prod

e as senhas é interessante passar por variaveis de ambiente


quando for rodar o jar
rodar java - jar e aquele nome que passa pra colocar se e prod ou dev
e depois preciso passar as variaveis de ambiente

ou exportando as variaveis de ambiente

ou pelo comando java - jar -dnomevariavel = valor




-----------agora deploy com arquivo war


alterar o pom - colocar o packaging war

adicionar dependenciar starter tomcat e scope provided

e na classe main exter de springboiot servetlet initializar
e sobrescrever o metodo configure
return builder.sources(nomedaclassemain.class)


-----------agora deploy na nuvem

Gerando imagem Docker da aplicação

voltar o padrao para jar

criar o arqvuivo Dockerfile na raiz do projeto (onde fica o pom)


FROM openjdk:8-jdk-alpine
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]


depois rodar o comando na pasta do projeto para criar a imagem do projeto: docker build -t nomequequiser 

comando : docker image list para ver se ta la


para rodar com docker comando : docker run nomequequiserqueecolheu

vai dar pau precisava setar o profile e as variaveis


docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE='prod' -e FORUM_DATABASE_URL='jdbc:h2:mem:alura-forum' -e FORUM_DATABASE_USERNAME='sa' -e FORUM_DATABASE_PASSWORD='' -e FORUM_JWT_SECRET='123456' alura/forum


-------agora deploya no heroku


quando for rodar no heroku, mudar uma propriedade na imagem pra limitar a memoria e adicionar a porta

FROM openjdk:8-jdk-alpine
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-Xmx512m","-Dserver.port=${PORT}","-jar","/app.jar"]

e no application. properties colocar
server.port=${PORT}


e setar as variaveis no proprio site do heroku na aplicacao que acabou de criar
 

