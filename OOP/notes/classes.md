# Classes

## Classes em JavaScript

As *classes* em JavaScript foram introduzidas no ES6 como uma forma mais clara e organizada de trabalhar com objetos e herança. Elas trazem uma sintaxe mais próxima de linguagens orientadas a objetos tradicionais, mas é importante entender que, por baixo dos panos, tudo ainda funciona com base em **prototypes**.

Ou seja, classes não substituem o modelo prototipal — elas apenas tornam seu uso mais intuitivo.

## Definindo uma classe

Uma classe é basicamente um molde para criar objetos.

```js
class Pessoa {
  constructor(nome, idade) {
    this.nome = nome;
    this.idade = idade;
  }

  falar() {
    console.log(`Olá, meu nome é ${this.nome}`);
  }
}
```

O método `constructor` é chamado automaticamente quando um novo objeto é criado a partir da classe.

## Criando instâncias

Para criar objetos (instâncias), usamos a palavra-chave `new`:

```js
const p1 = new Pessoa("Gabriel", 25);

p1.falar(); // Olá, meu nome é Gabriel
```

Cada instância possui suas próprias propriedades (`nome`, `idade`), mas compartilha os métodos definidos na classe.

## Métodos de instância

Os métodos definidos dentro da classe são adicionados ao prototype, o que significa que não são duplicados para cada objeto.

```js
class Calculadora {
  somar(a, b) {
    return a + b;
  }
}

const calc1 = new Calculadora();
const calc2 = new Calculadora();

console.log(calc1.somar === calc2.somar); // true
```

Ambos compartilham o mesmo método na memória.

## Herança com `extends`

Classes permitem herança de forma simples usando `extends`.

```js
class Animal {
  constructor(nome) {
    this.nome = nome;
  }

  comer() {
    console.log(`${this.nome} está comendo`);
  }
}

class Cachorro extends Animal {
  latir() {
    console.log("Au au!");
  }
}

const dog = new Cachorro("Rex");
dog.comer();
dog.latir();
```

Aqui, `Cachorro` herda todas as propriedades e métodos de `Animal`.

## Uso de `super`

Quando você define um construtor na classe filha, precisa chamar `super` para acessar o construtor da classe pai.

```js
class Cachorro extends Animal {
  constructor(nome, raca) {
    super(nome); // chama o construtor de Animal
    this.raca = raca;
  }
}
```

O `super` também pode ser usado para acessar métodos da classe pai.

## Métodos estáticos

Métodos estáticos pertencem à classe, não às instâncias.

```js
class Matematica {
  static somar(a, b) {
    return a + b;
  }
}

console.log(Matematica.somar(2, 3)); // 5
```

Você não precisa criar um objeto para usar esses métodos.

## Getters e setters

Classes suportam propriedades com comportamento dinâmico usando `get` e `set`.

```js
class Pessoa {
  constructor(nomeCompleto) {
    this.nomeCompleto = nomeCompleto;
  }

  get nome() {
    return this.nomeCompleto.split(" ")[0];
  }

  set nome(valor) {
    const partes = this.nomeCompleto.split(" ");
    partes[0] = valor;
    this.nomeCompleto = partes.join(" ");
  }
}

const p = new Pessoa("Gabriel Teixeira");

console.log(p.nome); // Gabriel

p.nome = "João";
console.log(p.nomeCompleto); // João Teixeira
```

Isso permite controlar leitura e escrita de propriedades.

## Campos de classe (*class fields*)

Versões mais modernas do JavaScript permitem definir propriedades diretamente na classe:

```js
class Contador {
  valor = 0;

  incrementar() {
    this.valor++;
  }
}
```

Isso evita a necessidade de inicializar tudo no construtor.

## Métodos privados

Com `#`, é possível criar membros privados:

```js
class Conta {
  #saldo = 0;

  depositar(valor) {
    this.#saldo += valor;
  }

  verSaldo() {
    return this.#saldo;
  }
}

const conta = new Conta();
conta.depositar(100);

console.log(conta.verSaldo()); // 100
// conta.#saldo → erro
```

Isso melhora o encapsulamento.

## Classes vs. funções construtoras

Antes das classes:

```js
function Pessoa(nome) {
  this.nome = nome;
}

Pessoa.prototype.falar = function () {};
```

Com classes:

```js
class Pessoa {
  constructor(nome) {
    this.nome = nome;
  }

  falar() {}
}
```

O comportamento é essencialmente o mesmo, mas a sintaxe com `class` é mais limpa e organizada.