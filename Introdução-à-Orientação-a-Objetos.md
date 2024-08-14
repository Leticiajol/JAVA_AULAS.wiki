*** Programação Orientada a Objetos (POO): Foca em organizar o código em "objetos" que combinam dados e comportamentos. Os objetos são instâncias de "classes", que servem como moldes para criar objetos com características e funcionalidades similares. A POO utiliza conceitos como encapsulamento, herança e polimorfismo para promover a reutilização e a modularidade do código. Exemplos de linguagens orientadas a objetos incluem Java, C++ e Python.**

*** Paradigma Estruturado: Foca em dividir o programa em funções ou procedimentos que manipulam dados. A ênfase está na sequência de instruções e no controle do fluxo de execução. O objetivo é tornar o código mais claro e fácil de manter, evitando o uso excessivo de jumps ou goto. O paradigma estruturado promove o uso de estruturas como loops, condicionais e funções para organizar e modularizar o código. Exemplos de linguagens estruturadas incluem C e Pascal.**

**Resumidamente, a POO organiza o código em torno de objetos e suas interações, enquanto o paradigma estruturado organiza o código em torno de funções e procedimentos.**

# Classes
Uma classe é a descrição de um grupo de objetos. O que define uma classe são suas características: 
* Nome da classe
* Conjunto de atributos (descrição)
* Conjunto de métodos (comportamento)

Exemplo: Muitas coisas podem ser consideradas como Objetos, um pet por exemplo pode ser considerado um pet. Considerando um cachorro como objeto podemos criar uma Classe para este objeto da seguinte maneira:

_**Nome da Classe: Cachorro.**_
_**Conjunto de atributos: raça, tamanho, peso, altura, temperamento, idade.**_
_**Conjunto de métodos: latir, passear, comer, dormir, brincar.**_

# Herança
A herança na orientação a objetos permite que você reutilize a estrutura e comportamento de uma classe. Ainda usando o exemplo da classe Cachorro, o cachorro tem características parecidas com de um gato, pois ambos são felinos de quatro patas e carnívoros. Imaginando que exista uma classe chamada "Gato" é possível que reutilizemos a estrutura da classe Gato na classe Cachorro e vice-versa pois possuem métodos (comportamentos) e alguns atributos em comum. 

# Polimorfismo
O Polimorfismo é a habilidade das variáveis terem "mais de um tipo". Portanto, se você tiver 4 classes, por exemplo, todas elas podem ter o mesmo método, porém, para cada método pode-se ter inúmeras variáveis e cada variável pode ter mais de um tipo.

Exemplo: Existe a classe "Cachorro" e a classe "Gato". Ambas possuem o método "emitir som". Porém, o gato pode emitir o som "miar" e o cachorro pode emitir o som "latir". Nesse exemplo, "miar" ou "latir" são tipos diferentes de variáveis, porém dentro do mesmo método.