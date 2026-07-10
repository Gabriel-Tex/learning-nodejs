# AJAX

## O que é AJAX

AJAX é uma técnica utilizada para permitir que páginas web se comuniquem com servidores sem precisar recarregar completamente a página. O nome vem de:

```text
Asynchronous JavaScript And XML
```

Apesar disso, atualmente o XML quase não é mais utilizado nesse contexto. Hoje, a enorme maioria das aplicações utiliza JSON para troca de dados.

O mais importante sobre AJAX não é o significado da sigla, mas sim a ideia que ela trouxe para a web moderna:

```text
permitir comunicação assíncrona entre navegador e servidor
```

Antes do AJAX, praticamente qualquer interação mais importante exigia um recarregamento completo da página. Se um usuário curtisse uma postagem, enviasse um formulário ou carregasse novos dados, o navegador precisava reconstruir toda a interface do zero.

Com AJAX, a aplicação consegue atualizar apenas as partes necessárias da tela. Isso tornou os sites muito mais rápidos, fluidos e interativos.

Quando você abre comentários sem recarregar a página, recebe mensagens em tempo real, vê notificações instantâneas ou rola um feed infinito em uma rede social, existe AJAX acontecendo por trás.

## Como a web funcionava antes do AJAX

No modelo tradicional, o navegador dependia muito mais do servidor para gerar páginas completas.

O fluxo era mais ou menos assim:

```text
usuário faz ação
↓
browser envia requisição
↓
servidor gera HTML completo
↓
página inteira recarrega
```

Isso gerava:

```text
lentidão
piscar de tela
experiência menos fluida
mais consumo de dados
```

A web era muito mais estática.

## O que o AJAX mudou

Agora o navegador pode conversar com o servidor “em segundo plano”, sem interromper a interface principal.

```text
usuário interage
↓
JavaScript envia requisição silenciosa
↓
servidor responde dados
↓
JavaScript atualiza apenas parte da página
```

Isso permitiu que aplicações web começassem a se comportar quase como programas desktop.

## O papel do JavaScript no AJAX

```js
fetch("https://jsonplaceholder.typicode.com/users")
  .then(resposta => resposta.json())
  .then(usuarios => {
    console.log(usuarios);
  });
```

Nesse caso:

1. O navegador envia uma requisição.
2. O servidor devolve dados.
3. O JavaScript recebe esses dados.
4. A página pode ser atualizada sem recarregar.

## O que significa “assíncrono”

AJAX depende fortemente de assincronismo. Quando uma requisição é enviada para um servidor, o navegador não fica travado esperando a resposta chegar. Em vez disso, o JavaScript continua executando outras partes da aplicação normalmente.

## O surgimento do `XMLHttpRequest`

```js
const xhr = new XMLHttpRequest();

xhr.open(
  "GET",
  "https://jsonplaceholder.typicode.com/users"
);

xhr.onload = function () {
  console.log(xhr.responseText);
};

xhr.send();
```

Apesar de revolucionário na época, o `XMLHttpRequest` possui uma sintaxe mais verbosa e difícil de manter em aplicações grandes.

## O surgimento do `fetch`

```js
fetch("https://jsonplaceholder.typicode.com/users")
  .then(resposta => resposta.json())
  .then(dados => {
    console.log(dados);
  });
```

O `fetch` funciona naturalmente com Promises e `async/await`.

## AJAX com `async/await`

```js
async function carregarUsuarios() {
  const resposta = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  const usuarios = await resposta.json();

  console.log(usuarios);
}

carregarUsuarios();
```

## O que realmente acontece em um `fetch`

```js
const resposta = await fetch(url);
```

Internamente:

```text
abrir conexão
enviar headers
enviar dados
esperar resposta
receber resposta
```

O objeto `Response` contém informações úteis:

```js
console.log(resposta.status);
console.log(resposta.ok);
console.log(resposta.headers);
```

## JSON e APIs

Exemplo de JSON:

```json
{
  "nome": "Gabriel",
  "idade": 20
}
```

Para convertê-lo em um objeto JavaScript:

```js
const dados = await resposta.json();
```

## Atualizando o HTML dinamicamente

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

## Requisições GET e POST

GET:

```js
fetch("/usuarios");
```

POST:

```js
fetch("/usuarios", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    nome: "Gabriel"
  })
});
```

## Headers e body

```js
headers: {
  "Content-Type": "application/json"
}
```

```js
body: JSON.stringify({
  nome: "Gabriel"
})
```

## Tratamento de erros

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

## Um detalhe importante sobre `fetch`

```js
const resposta = await fetch("/rota-inexistente");

console.log(resposta.ok); // false
```

Para tratar respostas HTTP de erro:

```js
if (!resposta.ok) {
  throw new Error("Erro na requisição");
}
```

## AJAX e aplicações modernas

Praticamente toda aplicação moderna depende de AJAX: redes sociais, webmails, painéis administrativos, chats e inúmeros outros sistemas.

## AJAX não é uma biblioteca

AJAX não é uma linguagem, API ou biblioteca. É apenas um conceito de comunicação assíncrona entre frontend e servidor.

Ele pode ser implementado com:

- `XMLHttpRequest`
- `fetch`
- Axios
- outras bibliotecas HTTP
- frameworks frontend