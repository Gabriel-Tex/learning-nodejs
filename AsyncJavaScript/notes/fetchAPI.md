# Fetch API

## O que é a Fetch API

A Fetch API é a API moderna do JavaScript utilizada para realizar requisições HTTP no navegador. Ela surgiu como uma alternativa mais simples, poderosa e legível ao antigo `XMLHttpRequest`.

Seu principal objetivo é permitir comunicação assíncrona entre frontend e servidor de maneira mais organizada e moderna.

Quando uma aplicação precisa:

- buscar dados de uma API;
- enviar formulários;
- autenticar usuários;
- carregar informações dinamicamente;
- atualizar conteúdo sem recarregar a página;

normalmente existe um `fetch()` envolvido.

Hoje, praticamente toda aplicação web moderna depende da Fetch API em algum nível.

## O problema que a Fetch API resolveu

Antes do `fetch`, requisições HTTP eram feitas principalmente usando `XMLHttpRequest`. O código ficava bastante verboso.

```js
const xhr = new XMLHttpRequest();

xhr.open("GET", "/api");

xhr.onreadystatechange = function () {
  if (xhr.readyState === 4 && xhr.status === 200) {
    console.log(xhr.responseText);
  }
};

xhr.send();
```

Com o `fetch`:

```js
fetch("/api")
  .then(resposta => resposta.json())
  .then(dados => {
    console.log(dados);
  });
```

A Fetch API trouxe uma abordagem moderna baseada em Promises.

## O que o `fetch()` realmente faz

```js
fetch("/api");
```

Fluxo:

```text
abre uma conexão HTTP
↓
envia uma requisição
↓
espera a resposta do servidor
↓
recebe os dados
↓
resolve uma Promise
```

O `fetch()` sempre retorna uma Promise.

## Estrutura básica do `fetch`

```js
fetch("https://jsonplaceholder.typicode.com/users")
  .then(resposta => {
    console.log(resposta);
  });
```

O valor recebido é um objeto `Response`.

## O objeto `Response`

```js
fetch("/api").then(resposta => {
  console.log(resposta.status);
  console.log(resposta.ok);
  console.log(resposta.headers);
});
```

| Propriedade | Significado |
|---|---|
| `status` | Código HTTP |
| `ok` | Indica sucesso HTTP |
| `headers` | Cabeçalhos da resposta |
| `url` | URL final da requisição |

## Entendendo `response.ok`

```js
fetch("/api")
  .then(resposta => {
    if (!resposta.ok) {
      throw new Error("Erro HTTP");
    }

    return resposta.json();
  });
```

`resposta.ok` é `true` para códigos entre 200 e 299.

## A resposta não vem pronta

O `fetch` não converte JSON automaticamente.

```js
fetch("https://jsonplaceholder.typicode.com/users")
  .then(resposta => resposta.json())
  .then(dados => {
    console.log(dados);
  });
```

## O método `.json()`

```js
const dados = await resposta.json();
```

Ele converte o corpo JSON da resposta em um objeto JavaScript.

## `.json()` também retorna uma Promise

```js
const dados = await resposta.json();
```

Por isso ele precisa ser aguardado com `await` ou encadeado com `.then()`.

## `fetch` com `async/await`

```js
async function buscarUsuarios() {
  const resposta = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const usuarios = await resposta.json();

  console.log(usuarios);
}

buscarUsuarios();
```

## Tratamento de erros com `try/catch`

```js
async function carregar() {
  try {
    const resposta = await fetch("/api");
    const dados = await resposta.json();

    console.log(dados);
  } catch (erro) {
    console.log("Erro:", erro);
  }
}
```

## Um detalhe importante sobre erros no `fetch`

```js
const resposta = await fetch("/rota-inexistente");

console.log(resposta.ok); // false
```

Respostas HTTP como 404 ou 500 não rejeitam a Promise automaticamente.

```js
if (!resposta.ok) {
  throw new Error("Erro na requisição");
}
```

## Requisições GET

```js
fetch("/usuarios");
```

## Enviando dados com POST

```js
fetch("/usuarios", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    nome: "Gabriel",
    idade: 20
  })
});
```

## O objeto de configuração

```js
fetch(url, {
  // opções
});
```

## A propriedade `method`

Valores comuns:

```text
GET
POST
PUT
PATCH
DELETE
```

## A propriedade `headers`

```js
headers: {
  "Content-Type": "application/json",
  Authorization: "Bearer TOKEN"
}
```

## A propriedade `body`

```js
body: JSON.stringify({
  nome: "Gabriel"
});
```

## PUT e PATCH

### PUT

```js
fetch("/usuarios/1", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    nome: "Gabriel",
    idade: 20
  })
});
```

### PATCH

```js
fetch("/usuarios/1", {
  method: "PATCH",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    idade: 21
  })
});
```

## DELETE

```js
fetch("/usuarios/1", {
  method: "DELETE"
});
```

## Atualizando HTML dinamicamente

HTML:

```html
<div id="usuarios"></div>
```

JavaScript:

```js
async function carregarUsuarios() {
  const resposta = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const usuarios = await resposta.json();

  const div = document.getElementById("usuarios");

  usuarios.forEach(usuario => {
    div.innerHTML += `<p>${usuario.name}</p>`;
  });
}

carregarUsuarios();
```

## Enviando formulários

```html
<input id="nome" type="text">
<button onclick="enviar()">Enviar</button>
```

```js
async function enviar() {
  const nome = document.getElementById("nome").value;

  const resposta = await fetch("/usuarios", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ nome })
  });

  const dados = await resposta.json();

  console.log(dados);
}
```

## Trabalhando com múltiplas requisições

```js
const [usuarios, posts] = await Promise.all([
  fetch("/usuarios").then(r => r.json()),
  fetch("/posts").then(r => r.json())
]);
```

## Abortando requisições

```js
const controller = new AbortController();

fetch("/api", {
  signal: controller.signal
});

controller.abort();
```

## CORS

Navegadores restringem requisições entre origens diferentes. O servidor precisa permitir explicitamente esse acesso.

## Credenciais e cookies

```js
fetch("/api", {
  credentials: "include"
});
```

## `fetch` e streaming

A Fetch API suporta streams, possibilitando downloads progressivos, uploads grandes e respostas contínuas.

## Diferença entre Fetch API e `XMLHttpRequest`

A Fetch API oferece:

- Promises nativas;
- código mais limpo;
- melhor legibilidade;
- suporte a streams;
- integração moderna.

## Relação entre AJAX e `fetch`

```text
AJAX → conceito
fetch → API HTTP moderna
```

## Fluxo mental para entender `fetch`

```text
"fetch envia uma requisição HTTP e devolve uma Promise com a resposta."
```

## Importância da Fetch API

A Fetch API é uma das tecnologias centrais do desenvolvimento frontend moderno e está presente em praticamente todas as aplicações web atuais.