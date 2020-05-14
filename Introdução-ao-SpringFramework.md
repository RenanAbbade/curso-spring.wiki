Introdução ao Spring

Spring Framework é um framework voltado para o desenvolvimento de aplicações corporativas para a plataforma Java, baseado nos conceitos de inversão de controle e injeção de dependências. Esta é a descrição padrão que encontramos na grande maioria dos materiais sobre o assunto. 

O problema essencial que levou a criação do Spring Framework, é decorrente do acoplamento.

O clássico "No Silver Bullet" aponta quatro dificuldades essenciais inerentes ao desenvolvimento de qualquer software:
	1. Conformidade: Todo software necessita estar compatível com o ambiente no qual será executado. Isto inclui as conformidades com o SO, acesso a interfaces de sistemas legados e as próprias restrições físicas do ambiente.
	2. Invisibilidade: Apesar dos avanços da UML, não existe uma solução definitiva. Boa parte é baseada em metáforas.
	3. Mutabilidade: Os requisitos de uma aplicação mudam constantemente, para isso deve-se projetar uma arquitetura que tenha o menor impacto possível dado este cenário.
	4. Complexidade: Com o desenvolvimento do software, o mesmo pode chegar em um cenário no qual os custos de manutenção se tornem proibitivos.

	
Robert Martin aponta em seu texto "O principio da inversão de dependências" aponta alguns sintomas de um projeto apodrecido:

	• Fragilidade: Altere um trecho, veja diversos outros se partirem.
	• Rigidez: Bugs surgem da resolução de outros.
	• Imobilidade: Componentes não podem ser reutilizados, sendo necessária sua reimplementação.
	• O ponto provocador do surgimento do Spring, foi o EJB, que é uma boa opção para desenvolvimento de aplicação distribuídas, porém somente isso.
	• O inicio de seu desenvolvimento foi em 2003

O servidor de aplicações java é chamado de Container EJB, no caso do Spring o chamamos de bean, um objeto de negócios.
Um bean possui o ciclo de vida gerenciado pelo container de injeção de dependências e inversão de controle.

JavaBean foi um padrão adotado pela Sun para escrita de componentes reutilizáveis. Todo Bean deve satisfazer três condições:
	1. Deve possuir um construtor público.
	2. Todos os seus atributos devem ser private ou protect, e encapsulados com getters e setters.
	3. Devem implementar a interface java.io.Serializable

class Pessoa implements java.io.Serializable { // construtor publico sem argumentos public Pessoa() {}
private String nome;
// getter public String getNome() {return this.nome;}
// setter public void setNome(String valor) {this.nome = valor;}
}

No Spring, trabalhamos com POJO ao inves de EJB

POJO(Plain Old Java object) é uma classe java normal que não precisa implementar nenhuma interface ou possuir determinada anotação para que possa ser gerenciada por um framework, implementa regras de negócio de uma forma ideal, ou seja, que se preocupa única e exclusivamente com a execução de nossos requisitos funcionais.

O spring possui um container leve pois:
	• Não é intruso ou são minimamente intrusivos.
	• Possuem inicialização rápida e consomem poucos recursos computacionais.
	• São independentes do ambiente de execução. O spring por exemplo pode ser executado tanto dentro quanto fora de um servidor de aplicações, ou até mesmo em applets
	• Definem requisitos minimos, quase que inexistentes para que um componente possa ser gerenciado.
	
Container nada mais é do que um ambiente isolado contido em um servidor que, diferentemente das máquinas virtuais, divide um único host de controle. Para contextualizar melhor, vamos imaginar um navio cargueiro com vários containers dentro. Se um dos recipientes se danificar, não afetará os outros ou o navio, pois cada um está isolado e protegido.
Esse isolamento de container, trazendo de volta para o mundo do desenvolvimento, possibilita uma utilização limitada do HD, memória RAM e processador. Ao utilizar um tipo de compartilhamento de kernel, os containers apresentam uma capacidade de economia de recursos maior do que as máquinas virtuais.

De <https://www.valuehost.com.br/blog/o-que-sao-containers/#O_que_sao_containers_e_para_que_servem> 


 Um container nos oferece algumas vantagens que justificam seu uso. A primeira delas diz respeito à plugabilidade.Dado que as implementações de nossos componentes são definidas pela configuração, fica muito fácil substituir uma implementação por outra sem quebrar o sistema.

Principio da injeção de dependências

Aplicando o principio de injeção de dependências, devemos construir interfaces que encapsulem
Comportamentos padrões e reutilizáveis por outras classes, encapsulando de fato a implementação final, e fazendo
Com que a classe integrador não possua conhecimento das classes de lógica.

Módulos de alto nível não devem depender de módulos de baixo nível, apenas devem depender de abstrações 
e Abstrações não devem depender de detalhes e sim detalhes devem depender de abstrações .

Na injeção de dependências, não é a classe cliente a responsável por definir quais serão suas dependências. Essa responsabilidade
É delegada a um container de injeção de dependências.

Porém, a injeção de dependencias não resolve todos os problemas, isto é papel da programação orientada a aspectos, que resolve problemas de alto 
Acoplamento.
Aspecto se refere a características comuns a vários pontos, ou seja, códigos duplicados, que no caso são isolados trazendo baixo acoplamento.




