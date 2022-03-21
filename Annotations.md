@Entity - Associar uma tabela com classe

@enablecaching


@Table(name="escolhe nome") - caso for diferente

@Column(name="escolhe nome")  - caso for diferente 

@Id - chave prima	

@GeneratedValue(strategy = GenerationType.IDENTITY) - para dizer que vai ser auto incremetal

@Enumerated(EnumType.STRING) - para mapear atributos enum pelo nome, porque senao ele salva o numero

@ManyToOne - para mapeamento de relacionamento, muitos produtos tem uma categoria, entao essa anotacao fica na classe produto no atributoo categoria

@OneToMany(mappedBy = "pedido",cascade=cascadetype) - com esse cascade, sempre que acontecer algo com a entidade , ele vai fazer tambem na entidade de relacionamento 

@NamedQuery = deixar consultas jpql dentro da propria entidade

-Mapeamentos OneToOne ou ManyToOne - é boa pratica colocar o (fetch = FetchType.Lazy)

@JoinColumn - Opcional, pois sempre vai criar com o nome ex: produto tem categoria - o nome vai ser categoria_id

@JoinColumns - usa quando é many to many

-@Embeddable - é nas classes que vao compor outra classe, Um cliente tem endereco, essa classe endereco vai ter o @Embeddable, e no atributo endereco tem @Embedded , dessa forma ele nao cria outra tabela

-@Embedded

-@EmbeddedId - quando voce vai criar uma classe para criar uma chave composta (id composto) essa annotation vai em cima do atributo



---------------------------------------------------
@Repository - classes que são repositorios

@Service - classes que sao services

@Query - em cima do do metodo ( da interface do repositorio), porque se criar um metodo ele vai usar derived query, mas se usar um nome estranho e quiser escrever na mao a consulta JPQL, usar essa anotacao

List<Funcionario> findByNome(String nome); ( derived query , o framework ja consegue enteder que quer fazer um select pelo nome
	
	@Query("SELECT f FROM Funcionario f WHERE f.nome = :nome AND f.salario = :salario, AND f.dataContratacao = dataContratacao")
	List<Funcionario> findNomeSalarioMaiorDataContratacao(String nome, BigDecimal salario, String dataContratacao);  - assim é JPQL, o nome esta fora do padrao entao usar o @QUERY e escrever a query












@Autowired - injetar os repositorios


@NotBlank - colocar nos atributos das classes de DTO para dizer que um campo nao pode ser vazio ou espaco branco

@RequestBody - para preencher o objeto com o que esta vindo do body da requisicao



@JsonIgnore - mesmo que o jsonmanaged e backreference







@PageableDefault(sort = "id", direction= Direction.DESC) - para configurar parametros default 





Assim que houver uma insercao,delecao ou alteracao

eu preciso avisar para limpar os caches

entao nos metodos de post, put, delete anoto com @CacheEvict(value="oNomeQueColoqueiNoCacheable", allEntries=true)