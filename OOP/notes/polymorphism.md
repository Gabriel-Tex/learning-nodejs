# Polimorfismo

Polimorfismo é um conceito fundamental da programação orientada a objetos que descreve a capacidade de diferentes entidades responderem de maneiras distintas à mesma operação. Em termos simples, significa que **o mesmo método pode ter comportamentos diferentes dependendo do contexto**.

Em JavaScript, o polimorfismo existe, mas não da mesma forma rígida que em linguagens como Java ou C++. Por ser uma linguagem dinâmica, ele acontece de forma mais flexível e, muitas vezes, implícita.

## A ideia central do polimorfismo

O princípio é que você pode tratar diferentes objetos de maneira uniforme, desde que eles compartilhem uma “interface” comum (mesmo que informal).

```js
function emitirSom(animal) {
  animal.falar();
}
```

Qualquer objeto que tenha um método `falar` pode ser usado aqui — não importa sua “classe”.

```js
const cachorro = {
  falar() {
    console.log("Au au");
  }
};

const gato = {
  falar() {
    console.log("Miau");
  }
};

emitirSom(cachorro);
emitirSom(gato);
```

Esse é um exemplo clássico de **polimorfismo por comportamento**.

## Polimorfismo com herança (override)

Quando usamos herança, o polimorfismo aparece na forma de **sobrescrita de métodos** (*method overriding*).

```js
class Animal {
  falar() {
    console.log("Som genérico");
  }
}

class Cachorro extends Animal {
  falar() {
    console.log("Au au");
  }
}

class Gato extends Animal {
  falar() {
    console.log("Miau");
  }
}
```

Agora:

```js
const animais = [
  new Cachorro(),
  new Gato()
];

animais.forEach(animal => animal.falar());
```

Mesmo chamando o mesmo método (`falar`), o comportamento muda dependendo do objeto. Isso é polimorfismo.

## Polimorfismo sem herança (duck typing)

JavaScript não exige herança para que o polimorfismo aconteça. Ele usa um conceito conhecido como **duck typing**:

> “Se parece um pato e faz quack como um pato, então é um pato.”

```js
const robo = {
  falar() {
    console.log("Beep boop");
  }
};

emitirSom(robo);
```

Mesmo sem relação com `Animal`, o objeto funciona porque possui o método esperado.

Esse tipo de polimorfismo é muito comum em JavaScript e torna o código mais flexível.

## Polimorfismo em funções

Funções em JavaScript também podem ser polimórficas, aceitando diferentes tipos de argumentos e se comportando de acordo com eles.

```js
function somar(a, b) {
  return a + b;
}

console.log(somar(2, 3));       // 5
console.log(somar("2", "3"));   // "23"
```

Aqui, o operador `+` se comporta de forma diferente dependendo dos tipos — isso também é uma forma de polimorfismo.

Outro exemplo:

```js
function imprimir(valor) {
  if (typeof valor === "string") {
    console.log("Texto:", valor);
  } else if (typeof valor === "number") {
    console.log("Número:", valor);
  }
}
```

## Polimorfismo com métodos nativos

Muitos métodos nativos do JavaScript já são polimórficos.

Por exemplo, `toString()`:

```js
(123).toString();      // "123"
true.toString();       // "true"
[1, 2, 3].toString();  // "1,2,3"
```

O mesmo método existe em diferentes tipos, mas cada um implementa seu próprio comportamento.