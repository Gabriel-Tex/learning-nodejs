# Herança

## Herança em JavaScript

Herança é um mecanismo que permite que um objeto ou estrutura reutilize propriedades e comportamentos de outro. Em JavaScript, esse conceito está diretamente ligado ao sistema de **prototypes**, o que torna a herança mais flexível do que em linguagens clássicas baseadas exclusivamente em classes.

Na prática, herdar significa evitar repetição de código e organizar melhor responsabilidades, permitindo que estruturas mais específicas aproveitem comportamentos já definidos em estruturas mais genéricas.

---

## Herança baseada em protótipos

A forma mais fundamental de herança em JavaScript ocorre através da **cadeia de protótipos**. Um objeto pode herdar diretamente de outro usando `Object.create`.

```jsx
const animal= {
    comer() {
        console.log("Comendo...");
    }
};

const cachorro=Object.create(animal);

cachorro.latir=function () {
    console.log("Latindo...");
};

cachorro.comer();// herdado de animal
cachorro.latir();// próprio
```

Nesse exemplo, `cachorro` herda o método `comer` de `animal`. Quando o JavaScript não encontra a propriedade no objeto atual, ele sobe na cadeia de protótipos até encontrar.

Esse modelo é chamado de **herança por delegação**: o objeto não copia o comportamento, ele delega a outro objeto.

---

## Herança com funções construtoras

Antes da sintaxe moderna, a herança era implementada usando funções construtoras e manipulação manual do `prototype`.

```jsx
function Animal(nome) {
    this.nome=nome;
}

Animal.prototype.comer=function () {
    console.log(`${this.nome} está comendo`);
};

function Cachorro(nome) {
    Animal.call(this,nome); // herda propriedades
}

// herda métodos
Cachorro.prototype=Object.create(Animal.prototype);
Cachorro.prototype.constructor=Cachorro;

Cachorro.prototype.latir=function () {
    console.log("Au au!");
};

const dog=new Cachorro("Rex");
dog.comer();
dog.latir();
```

Aqui, a herança acontece em dois níveis:

- `Animal.call(this, nome)` copia propriedades da função pai
- `Object.create(Animal.prototype)` conecta os prototypes

Esse padrão era muito comum antes das classes.

---

## Herança com `class` (ES6)

Com a introdução das classes, a herança ficou mais simples e legível, usando a palavra-chave `extends`.

```jsx
class Animal {
    constructor(nome) {
        this.nome=nome;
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

const dog=newCachorro("Rex");
dog.comer();
dog.latir();
```

Aqui, `Cachorro` herda automaticamente tudo de `Animal`.

Se você quiser acessar o construtor da classe pai:

```jsx
class Cachorro extends Animal {
    constructor(nome,raca) {
        super(nome);// chama o construtor de Animal
        this.raca=raca;
    }
}
```

O `super` é essencial para inicializar corretamente a herança.

---

## Sobrescrita de métodos (override)

Uma classe filha pode redefinir métodos da classe pai:

```jsx
class Animal {
    falar() {
        console.log("Som genérico");
    }
}

class Gato extends Animal {
    falar() {
        console.log("Miau");
    }
}

const gato=newGato();
gato.falar();// "Miau"
```

Aqui, o método da classe filha substitui o da classe pai.

Se quiser reutilizar o comportamento original:

```jsx
class Gato extends Animal {
    falar() {
        super.falar();
        console.log("Miau");
    }
}
```

---

## Herança vs composição

Embora herança seja poderosa, ela nem sempre é a melhor escolha. Em muitos casos, a **composição** (combinar objetos) é mais flexível.

Herança:

```jsx
class Ave {
    voar() {}
}

class Pinguim extends Ave {}// problema: pinguim não voa
```

Composição:

```jsx
const voar= {
    voar() {
        console.log("Voando");
    }
};

const nadar= {
    nadar() {
        console.log("Nadando");
    }
};

const pinguim=Object.assign({},nadar);
```

Nesse caso, você escolhe exatamente quais comportamentos incluir, sem herdar coisas desnecessárias.