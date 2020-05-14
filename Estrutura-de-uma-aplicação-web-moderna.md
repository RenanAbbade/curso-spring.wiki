Packages

Os códigos fontes deverão estar dentro de Main, no package definido na criação do projeto.

Packages por definição de escopo/arquitura:
	• Domain / Model: Classes que implementam os objetos da aplicação, responsaveis somente por apresentar a estrutura de um objeto, seus atributos e métodos básicos getters/setters/constructors/HashCode e etc pode-se ter definições/ Annotations de ORM (Mapeamento de objeto relacional), se utilizado JPA/Hibernate, a mesma terá anotações como @Entity @Id @Colums e etc.
	• Controllers/Resources: Responsáveis por controlar a aplicação, as classes controllers são acessadas por endpoints que por sua vez são acessadas pela definição da URL no browser, sendo o sistema de arquivos da aplicação funcionando por diretórios. Logo -> localhost:8080/categorias, irá acessar o @RestController com valor mapeado para "/categorias".
		○ Ex de controller que utiliza Spring:
		○ @RestController public class IndexController{ @GetMapping(value="/categoria") public String getMessage(){return "O endpoint é esse"}}
	• View: Camada onde fica os arquivos estáticos visuais, como .html, .jsp. Realmente o layout da página que pode ser dinamicamente alterado com o uso de linguagem de script, como o scriptlet do jsp, ou razor pages do .net.
	• Repositories: Pattern implementado para acesso aos dados do banco, utilizando JPA, as interfaces repositories herdam da interface JpaRepository(<class, Id<),  utilizando diretamente os métodos da classe pai.
		○ Ex de repositorie jpa
			§ @Repository public interface CategoriaRepository extends JpaRepository <Categoria, Integer>{}
Services/Adapter: Camada responsavel por interligar a camada de Resource da aplicação com a camada de acesso a dados, no caso são os services que possuem um atributo de composição da classe repositorie, que realizam o acesso a dados.