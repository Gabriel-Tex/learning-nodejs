# Prototypes em JavaScript

O conceito de *prototype* é um dos pilares do funcionamento dos objetos em JavaScript. Diferente de linguagens orientadas a objetos tradicionais, que usam classes como base principal, JavaScript utiliza um modelo baseado em **prototipagem**, onde objetos podem herdar diretamente de outros objetos.

---

## A ideia central: herança por protótipo

Todo objeto em JavaScript possui uma ligação interna com outro objeto, chamado de seu **prototype**. Quando você tenta acessar uma propriedade que não existe no objeto atual, o JavaScript automaticamente procura essa propriedade no prototype.

Se não encontrar, ele continua subindo na cadeia até chegar em `null`. Esse processo é chamado de **prototype chain**.

```jsx
const animal= {
  falar() {
    console.log("Som genérico");
  }
};

const cachorro = Object.create(animal) 

cachorro.falar();// "Som genérico"
```

Aqui, `cachorro` não possui o método `falar`, mas herda de `animal`.

---

## A cadeia de protótipos (Prototype Chain)

Esse mecanismo de busca encadeada é essencial.

```jsx
const avo= { a:1 };
const pai=Object.create(avo);
pai.b=2;

const filho=Object.create(pai);
filho.c=3;

console.log(filho.a);// 1
```

O JavaScript procura:

1. no objeto `filho`
2. depois em `pai`
3. depois em `avo`
4. até chegar em `null`

Essa cadeia permite reutilização de comportamento sem duplicação.

---

## O papel do `__proto__` e `[[Prototype]]`

Internamente, todo objeto possui uma propriedade chamada `[[Prototype]]`. Em muitos ambientes, você pode acessá-la via `__proto__` (embora não seja recomendado para uso direto em código moderno).

```jsx
const obj= {};
console.log(obj.__proto__);
```

A forma moderna e recomendada de acessar ou definir o prototype é:

```jsx
Object.getPrototypeOf(obj);
Object.setPrototypeOf(obj, outroObjeto);

// dessa maneira, os objetos são encadeados
// Temos obj -> outroObjeto -> Object.prototype
// obj pode utilizar todos os métodos dos objetos acima dele
```

---

## Funções construtoras e `prototype`

Antes das classes modernas, a forma principal de criar “tipos” em JavaScript era usando funções construtoras.

```jsx
function Pessoa(nome) {
    this.nome=nome;
}

Pessoa.prototype.falar=function () {
    console.log(`Olá, meu nome é${this.nome}`);
};

const p1= new Pessoa("Gabriel");
p1.falar();
```

Aqui, o método `falar` não fica em cada instância, mas sim no `Pessoa.prototype`. Isso evita duplicação de memória.

Quando você usa `new`, o JavaScript:

1. cria um novo objeto
2. define o prototype desse objeto como `Pessoa.prototype`
3. executa a função construtora com `this` apontando para o novo objeto

---

## Prototype em factory functions

```jsx
function criaPessoa(nome, sobrenome){
    const pessoaPrototype = {
        falar(){
            código
        }
        comer(){
            código
        }
        beber(){
            código
        }
    };
    
    return Object.create(pessoaPrototype, {
        nome: { value: nome },
        sobrenome: { value: sobrenome } 
    });
}
```

## Classes são “açúcar sintático”

Com a introdução de `class`, a sintaxe ficou mais familiar, mas o funcionamento continua sendo baseado em prototypes.

```jsx
class Pessoa {
    constructor(nome) {
        this.nome = nome;
    }

    falar() {
        console.log(`Olá, meu nome é${this.nome}`);
    }
}

const p1= new Pessoa("Gabriel");
```

Internamente, isso ainda usa `Pessoa.prototype`. Ou seja, classes em JavaScript não substituem prototypes — apenas tornam seu uso mais elegante.

---

## Sobrescrita de propriedades (shadowing)

Se um objeto define uma propriedade com o mesmo nome de uma propriedade no prototype, ele “sobrescreve” (shadowing) essa propriedade.

```jsx
const animal = {
  som:"genérico"
};

const gato = Object.create(animal);
gato.som = "miau";

console.log(gato.som); // "miau"
```

Aqui, o valor no objeto `gato` tem prioridade sobre o prototype.

---

## Métodos de verificação

Você pode verificar propriedades próprias e herdadas:

```jsx
const obj= { a:1 };

console.log(obj.hasOwnProperty('a'));// true
console.log(obj.hasOwnProperty('toString'));// false
```

Já o operador `in` verifica toda a cadeia:

```jsx
console.log('toString' in obj);// true
```

---

## Quando usar prototypes diretamente

Na prática moderna, você raramente manipula prototypes manualmente, pois `class` resolve a maioria dos casos. No entanto, entender prototypes é essencial para:

- compreender herança em JavaScript
- entender como bibliotecas funcionam internamente
- otimizar uso de memória (métodos compartilhados)
- evitar bugs relacionados à cadeia de protótipos