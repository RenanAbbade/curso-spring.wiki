Como eu digo ao Spring framework que dependências de uma classe gerenciar?

Fazendo com que uma classe se torne um componente gerenciável, com a annotation @Bean, @Component, ou suas ramificações como @Service, @Entity etc.

Para dizer que um atributo de uma classe é uma dependência da mesma, além de inserir uma anotação @Component na classe, é necessário em seus atributos inserir a anotação @Autowired, de modo que o Spring fique responsável por gerenciar as dependências dessa classe, assim o Spring irá percorrer a aplicação e encontrar classes que deem match com a dependência necessária, ou seja, que herdam da classe base deste objeto.

O Core do Spring Framework é a injeção de dependências, e o mesmo faz isso ao entender as annotations utilizadas nas classes e gerenciando suas possíveis dependências, como em um instancia mento automático.

Na execução da aplicação o Spring procura por possíveis classes que são candidatas a componentes gerenciáveis, geralmente estão com a annotation @Component, ou alguma annotation Spring derivada de component.

Terminologias:

-Beans: São as instancias que o Spring gerencia.

-Autowired: Se trata do processo em que o Spring identifica as dependências e identifica as correspondências para essas dependências e as preenche.

-Injeção de dependências: Quando injetamos um atributo em um component, estamos injetando uma dependência na classe.

-Inversão de controle: É basicamente em vez de deixar o controle de gerenciamento da própria classe, com ela mesma, fazemos com que o Container Spring gerencie as dependências da classe.

-IOC Container: Representa qualquer processo que implementa a inversão de controle, no contexto da aplicação Spring, trata-se do contexto da aplicação.

-Application Context: É aonde todos os beans são criados e gerenciados, a parte mais importante do SpringFramework, onde todo o Core do framework acontece.


Uso do @Primary

Se tenho dois componentes que implementam uma mesma interface, como o spring irá saber qual componente desejo utilizar e realizar a injeção automática de dependências?

Se existe um preferencia sobre qual componente de uma interface se quer instanciar, pode-se utilizar a annotation @Primary antes da classe, para que  o Spring entenda e de prioridade a tal classe para ser instanciada.

Se a injeção de dependências for implementada corretamente, é um fator de grande facilidade na utilização de testes unitários.


**Bean Scope**

Dado o seguinte codigo:

Person p1 = applicationContext.getBean(Person.class);
Person p2 = applicationContext.getBean(Person.class);

Singleton: Default ao utilizae o applicationContext, Uma instancia por Spring Context, sendo as duas acima se referir em memória a mesma instancia.
Prototype: Novo bean sempre que refeita a request.
Se eu quiser instanciar multiplas instancias de determinado bean, utilizo a annotation @Scope("prototype") antes da declaração da classe, porém esta não é uma boa prática.
Uma melhor pratica seria @Scope (ConfigurableBeanFactory.SCOPE_PROTOTYPE).
De forma funcional, p1 e p2 seriam instancias diferentes, com endereços de memórias diferentes.

@PostConstruct: O método que ostenta acima de sua assinatura esta annotation Inicializa o bean(classe) imediatamente após que suas dependências forem carregadas.

CDI : Context and Dependency Injection
Se trata de uma padrão de injeção de dependencia do JAVA EE, que suporta mais annotations, tal como: 
@Inject(@Autowired), @Named(Component & Qualifier), @Singleton(@Scope("singleton"))
CDI no caso é como uma interface, ou contrato, que diz como realizar a injeção de dependencia em Java, assim como o JPA, que é implementado pelo Hibernate, o CDI é implementado pelo IoC do Spring

@SpringBootConfiguration

A anotação acima, é uma pacote de diversas outras anotações do spring core em uma, como @Configuration, @ComponentScan, entre outras, é a principal anotação do SpringBoot, responsável pela rápida montagem de ambiente da aplicação. Se utiliza @SpringBootApplication, seria um superSet da Configuration que a mantém implicita.

A inversão de controle advinda do Spring, em resumo, faz basicamente com que o Framework entenda quando realizar a instanciação de um determinado bean, ao utilizar por exemplo a annotation @Autowired.

Assim o Spring Context se torna responsável por gerenciar a injeção de dependencias dos beans.

Onde utilizar as ramificações especificas de @Component:

@Service - Camada de lógica do negócio, tudo que for referente a manipulação de objetos.
@Repository - Camada que realiza conexão com o banco de dados, especificando os métodos DAO.
@Controller - Utilizado no padrão MVC para controlar e inicializar/chamar funções da aplicação.
@RestController - Apropriação do controller para aplicações de arquitetura REST, utilizar em classes de Resource, que expoem endpoints para retornarem recursos dentro de uma API.

Lendo uma propriedade de um arquivo properties

Para ler um valor de um atributo dentro de properties, tal como abaido, deve-se utilizar a annotation @Value

App.properties:

Ext.service.url = www.facebook.com

Classe:

@Value("${Ext.service.url}")
Private String URL_EXT_SERVICE;


Para configurar o properties exato, devo ir na classe de contexto da aplicação e definir acima do nome da classe:
@PropertySource("classpath:app.properties")