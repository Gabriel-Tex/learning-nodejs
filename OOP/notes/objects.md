# Objetos

## Sintaxe

```js
const objeto = {
  atributo1: valor,
  atributo2: valor2,
  atributo3: valor3,

  fun1() {
    // código
  },

  fun2() {
    // código usando this.atributo1 e this.atributo2
  }
};
```

## Instanciação

```js
// Construtor
const objeto1 = new Object();

objeto1.atributo1 = "valor";
objeto1.atributo2 = "valor";

// Removendo atributo
delete objeto1.atributo1;

// Literal
const objeto2 = {
  atributo1: "valor",
  atributo2: "valor"
};
```

## Acesso

```js
objeto.atributo;

objeto["atributo"];
```

## Factory Functions

```js
function factory(atributo1, atributo2, atributo3) {
  return {
    atributo1: atributo1,
    atributo2: atributo2,
    atributo3: atributo3
  };
}

// Caso os atributos tenham os mesmos identificadores que os parâmetros:
function factory(atributo1, atributo2, atributo3) {
  return { atributo1, atributo2, atributo3 };
}

// Criando objeto
const objeto = factory(atributo1, atributo2, atributo3);

// Getters e setters
function criaPessoa(nome) {
  return {
    get nome() {
      return nome;
    },
    set nome(valor) {
      nome = valor;
    }
  };
}
```

## Constructor Functions

```js
// Por convenção, inicia-se com letra maiúscula
function Objeto(atributo1, atributo2) {
  this.atributo1 = atributo1;
  this.atributo2 = atributo2;
}

// Criando objeto
const objeto = new Objeto(atributo1, atributo2);

// Tornando atributos imutáveis
function Objeto(atributo1, atributo2) {
  this.atributo1 = atributo1;
  this.atributo2 = atributo2;

  Object.freeze(this);
}

// OBS.: o const na instanciação do objeto só diz respeito à referência,
// não ao valor de seus atributos.

// Getters e setters
function Pessoa(nome) {
  Object.defineProperty(this, "nome", {
    enumerable: true,
    configurable: true,
    get: function () {
      return nome;
    },
    set: function (valor) {
      nome = valor;
    }
  });
}
```

## Métodos úteis de objetos

### `Object.defineProperty()` e `Object.defineProperties()`

Permitem definir ou redefinir propriedades e seus descritores.

### `Object.freeze()`

```js
Object.freeze(objeto); // torna os atributos daquele objeto imutáveis
```

### `Object.keys()`, `Object.values()` e `Object.entries()`

```js
Object.keys(objeto);    // retorna um array com as chaves
Object.values(objeto);  // retorna um array com os valores
Object.entries(objeto); // retorna um array de pares [chave, valor]
```

### `Object.assign()`

O `Object.assign()` é usado para copiar propriedades de um ou mais objetos para um objeto alvo.

```js
const alvo = { a: 1 };
const fonte = { b: 2, c: 3 };

Object.assign(alvo, fonte);

console.log(alvo); // { a: 1, b: 2, c: 3 }
```

Também é muito utilizado para clonar objetos:

```js
const original = { x: 10, y: 20 };
const copia = Object.assign({}, original);
```

Ou para combinar múltiplos objetos:

```js
const obj = Object.assign({}, { a: 1 }, { b: 2 }, { c: 3 });
```

Ele faz uma **cópia rasa (*shallow copy*)**: objetos aninhados continuam sendo compartilhados por referência.

### `Object.getOwnPropertyDescriptor()`

Retorna os descritores de uma propriedade específica.

```js
const obj = {
  nome: "Gabriel"
};

const descriptor = Object.getOwnPropertyDescriptor(obj, "nome");
console.log(descriptor);
```

Saída típica:

```js
{
  value: "Gabriel",
  writable: true,
  enumerable: true,
  configurable: true
}
```

### Operador spread (`...`)

Permite “espalhar” propriedades de um objeto dentro de outro.

```js
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3 };

const combinado = { ...obj1, ...obj2 };
console.log(combinado); // { a: 1, b: 2, c: 3 }
```

Clonando objetos:

```js
const original = { x: 10, y: 20 };
const copia = { ...original };
```

Sobrescrevendo propriedades:

```js
const usuario = { nome: "Gabriel", idade: 25 };

const atualizado = {
  ...usuario,
  idade: 26
};

console.log(atualizado);
// { nome: "Gabriel", idade: 26 }
```

## Objetos nativos

### Objeto math

#### Métodos

```jsx
Math.floor(num); // piso de num
Math.ceil(num); // teto de num
Math.round(num) // arredonda para o mais próximo

Math.max(2, 5, 6, 12);
Math.min(2, 5, 6, 12);

Math.random(); // números aleatórios entre 0 e 1

Math.pow(10, 3);
Math.sqrt(4, 2);
```

#### Atributos

```jsx
Math.PI
```

### Objeto window

#### alert

- Bloco de alerta

```jsx
alert("mensagem de alerta");
```

#### prompt

- Bloco de input

```jsx
prompt("entre uma mensagem");
```

#### confirm

- Bloco de confirmação
- Retorna um valor booleano

```jsx
confirm("confirme");
```

### Objeto date

#### Instanciando data

```jsx
const data = new Date(2019, 4, 20, 20, 15, 59, 100);
// ou
const data = new Date("2019-04-20 20:15:59.100");

console.log("Dia do mês: ", data.getDate());
console.log("mês: ", data.getMonth());
console.log("Ano: ", data.getFullYear());
console.log("Hora: ", data.getHours());
console.log("Min: ", data.getMinutes());
console.log("Seg: ", data.getSeconds());
console.log("ms: ", data.getMilliseconds());
console.log("Dia da semana: ", data.getDay());
console.log(data.toString());
console.log(Date.now());
```

#### Formatando zero à esquerda

```jsx
function zeroAEsquerda (num) {
  return num >= 10 ? num : `0${num}`;
}

function formataData(data) {
  const dia = zeroAEsquerda(data.getDate());
  const mes = zeroAEsquerda(data.getMonth() + 1);
  const ano = zeroAEsquerda(data.getFullYear());
  const hora = zeroAEsquerda(data.getHours());
  const min = zeroAEsquerda(data.getMinutes());
  const seg = zeroAEsquerda(data.getSeconds());

  return `${dia}/${mes}/${ano} ${hora}:${min}:${seg}`;
}

const data = new Date();
const dataBrasil = formataData(data);
console.log(dataBrasil);
```

#### Formatando estilo da data

```jsx
const h1 = document.querySelector(".container h1");
const data = new Date();
h1.innerHTML = data.toLocalDateString("pt-BR", {dateStyle: "full", timeStyle: "short"});
```

#### Intervalos

```jsx
setInterval(function(){}, t); // function será executada a cada tms

setTimeout(function(){}, t); // function será executada até tms
```

### Objeto `Map`

O `Map` é uma estrutura de dados introduzida no ES6 que representa uma coleção de pares **chave → valor**, semelhante a um objeto comum (`{}`). No entanto, ele foi projetado para resolver algumas limitações dos objetos tradicionais, oferecendo mais flexibilidade e previsibilidade.

Enquanto objetos foram pensados originalmente como estruturas genéricas, o `Map` foi criado especificamente para atuar como um dicionário eficiente.

---

#### Diferença conceitual entre `Map` e objeto

Embora ambos armazenem pares chave-valor, há diferenças importantes.

Em objetos, as chaves são convertidas para **string** (ou `Symbol`). Já no `Map`, as chaves podem ser **qualquer tipo de valor**, incluindo objetos, funções ou até outros maps.

```jsx
const mapa= new Map();

mapa.set(1,'número');
mapa.set('1','string');

console.log(mapa.get(1));// 'número'
console.log(mapa.get('1'));// 'string'
```

Aqui, `1` e `'1'` são tratados como chaves diferentes — algo que não acontece em objetos comuns.

---

#### Criando e manipulando um `Map`

A criação é simples:

```jsx
const mapa = new Map();
```

#### Adicionando valores (`set`)

```jsx
mapa.set('nome','Gabriel');
mapa.set('idade',25);
```

O método `set` retorna o próprio `Map`, permitindo encadeamento:

```jsx
mapa.set('a',1).set('b',2);
```

---

#### Acessando valores (`get`)

```jsx
console.log(mapa.get('nome'));// Gabriel
```

Se a chave não existir, retorna `undefined`.

---

#### Verificando existência (`has`)

```jsx
console.log(mapa.has('idade'));// true
```

---

#### Removendo elementos (`delete`)

```jsx
mapa.delete('idade');
```

---

#### Limpando tudo (`clear`)

```jsx
mapa.clear();
```

---

#### Tamanho do `Map`

Diferente de objetos, que exigem métodos como `Object.keys(obj).length`, o `Map` possui uma propriedade direta:

```jsx
console.log(mapa.size);
```

---

#### Iteração em `Map`

Um dos grandes pontos fortes do `Map` é a facilidade de iteração.

```jsx
const mapa = new Map([
  ['nome','Gabriel'],
  ['idade',25]
]);

for (const [chave,valor] of mapa) {
	console.log(chave,valor);
}
```

Também existem métodos específicos:

```jsx
mapa.keys();// iterador de chaves
mapa.values();// iterador de valores
mapa.entries();// pares [chave, valor]
```

---

#### Ordem de inserção

Diferente de objetos (onde a ordem pode ser confusa em alguns casos), o `Map` **mantém a ordem de inserção** de forma consistente.

```jsx
const mapa = new Map();

mapa.set('a',1);
mapa.set('b',2);
mapa.set('c',3);

for (const [k,v] of mapa) {
	console.log(k);
}
// a, b, c
```

---

#### Usando objetos como chave

Uma das características mais poderosas do `Map` é permitir objetos como chave.

```jsx
const usuario1= { id:1 };
const usuario2= { id:2 };

const mapa= new Map();

mapa.set(usuario1,'Admin');
mapa.set(usuario2,'User');

console.log(mapa.get(usuario1));// Admin
```

Isso não é possível com objetos comuns, pois eles converteriam as chaves para string (`"[object Object]"`).

---

#### Inicialização com valores

Você pode criar um `Map` já com dados:

```jsx
const mapa= new Map([
  ['a',1],
  ['b',2]
]);
```