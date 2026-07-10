# Async/Await em JavaScript

## O que é `async/await`

`async/await` é uma sintaxe criada para trabalhar com código assíncrono de forma mais simples e legível.

Internamente, ela continua usando Promises. A diferença está apenas na forma de escrever o código.

Antes do `async/await`, fluxos assíncronos eram normalmente escritos usando `.then()` e `.catch()`. Embora funcionassem bem, cadeias grandes de Promises podiam começar a ficar difíceis de acompanhar.

Exemplo usando Promises:

```js
buscarUsuario()
  .then(usuario => {
    return buscarPosts(usuario.id);
  })
  .then(posts => {
    console.log(posts);
  })
  .catch(erro => {
    console.log(erro);
  });
```

Mesmo fluxo usando `async/await`:

```js
async function executar() {
  try {
    const usuario = await buscarUsuario();
    const posts = await buscarPosts(usuario.id);

    console.log(posts);
  } catch (erro) {
    console.log(erro);
  }
}

executar();
```

A principal vantagem é que o código passa a parecer síncrono, mesmo sendo assíncrono.

## A palavra-chave `async`

Quando uma função é marcada com `async`, ela automaticamente passa a retornar uma Promise.

```js
async function exemplo() {
  return "Olá";
}
```

Mesmo retornando uma string simples, o JavaScript transforma isso em uma Promise resolvida.

```js
exemplo().then(resultado => {
  console.log(resultado);
});
```

Saída:

```text
Olá
```

Na prática, isto acontece internamente:

```js
function exemplo() {
  return Promise.resolve("Olá");
}
```

## A palavra-chave `await`

O `await` serve para esperar uma Promise terminar.

Ele só pode ser usado dentro de funções `async`.

```js
function esperar() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Terminou");
    }, 2000);
  });
}

async function executar() {
  const resultado = await esperar();

  console.log(resultado);
}

executar();
```

Fluxo:

1. `executar()` começa;
2. `await` pausa a função;
3. a Promise termina após 2 segundos;
4. o valor resolvido é armazenado em `resultado`;
5. o código continua.

## O `await` não trava o programa

O `await` pausa apenas a função assíncrona atual. O restante da aplicação continua executando normalmente.

```js
function esperar() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Promise concluída");
    }, 2000);
  });
}

async function executar() {
  console.log("Antes do await");

  const resultado = await esperar();

  console.log(resultado);
}

console.log("Início");

executar();

console.log("Fim");
```

Saída:

```text
Início
Antes do await
Fim
Promise concluída
```

## `await` sempre espera uma Promise

```js
async function exemplo() {
  const valor = await Promise.resolve(10);

  console.log(valor);
}

exemplo();
```

O JavaScript também aceita valores comuns:

```js
async function exemplo() {
  const valor = await 5;

  console.log(valor);
}

exemplo();
```

Internamente, o valor é convertido em uma Promise resolvida.

## Tratamento de erros com `try/catch`

Quando uma Promise falha dentro de um `await`, ocorre uma exceção.

```js
function buscarDados() {
  return new Promise((resolve, reject) => {
    reject("Erro na requisição");
  });
}

async function executar() {
  try {
    const dados = await buscarDados();

    console.log(dados);
  } catch (erro) {
    console.log("Erro capturado:", erro);
  }
}

executar();
```

## Fluxo sequencial com `await`

```js
function tarefa(nome, tempo) {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(nome);
    }, tempo);
  });
}

async function executar() {
  const t1 = await tarefa("A", 1000);
  console.log(t1);

  const t2 = await tarefa("B", 1000);
  console.log(t2);

  const t3 = await tarefa("C", 1000);
  console.log(t3);
}

executar();
```

Tempo total aproximado:

```text
3 segundos
```

## Executando tarefas em paralelo

Se as operações forem independentes, é melhor iniciá-las juntas:

```js
async function executar() {
  const promessaUsuario = buscarUsuario();
  const promessaPosts = buscarPosts();

  const usuario = await promessaUsuario;
  const posts = await promessaPosts;

  console.log(usuario);
  console.log(posts);
}
```

Ou usando `Promise.all()`:

```js
async function executar() {
  const [usuario, posts] = await Promise.all([
    buscarUsuario(),
    buscarPosts()
  ]);

  console.log(usuario);
  console.log(posts);
}
```

Agora as duas operações acontecem simultaneamente.

## `async/await` com `fetch`

```js
async function buscarUsuarios() {
  const resposta = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const dados = await resposta.json();

  console.log(dados);
}

buscarUsuarios();
```

Fluxo:

1. `fetch()` faz a requisição;
2. `await` espera a resposta chegar;
3. `resposta.json()` converte o JSON;
4. o resultado final é exibido.