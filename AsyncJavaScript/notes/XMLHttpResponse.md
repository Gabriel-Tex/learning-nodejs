# AJAX → XMLHttpResponse

## O que é XMLHttpRequest

`XMLHttpRequest`, frequentemente abreviado como `XHR`, é uma API do navegador usada para realizar requisições HTTP através do JavaScript.

Foi durante muitos anos a principal forma de implementar AJAX na web.

Com ele, o navegador consegue se comunicar com servidores em segundo plano, sem precisar recarregar a página inteira.

Hoje o `fetch` é o padrão moderno, mas entender `XMLHttpRequest` continua sendo importante porque:

- ele foi a base do AJAX por muitos anos
- muitos sistemas antigos ainda utilizam XHR
- diversas bibliotecas foram construídas em cima dele
- ele ajuda a entender como requisições HTTP funcionam no navegador

---

# O problema que o XMLHttpRequest resolveu

Antes do AJAX e do XHR, aplicações web eram muito limitadas.

Sempre que o usuário realizava alguma ação importante, o navegador precisava recarregar completamente a página.

O fluxo antigo era:

```
usuário faz ação
↓
browser envia requisição
↓
servidor devolve HTML completo
↓
página inteira recarrega
```

Isso tornava a experiência lenta e pouco fluida.

O `XMLHttpRequest` mudou esse cenário permitindo:

```
enviar requisições em segundo plano
↓
receber dados do servidor
↓
alterar apenas partes da interface
```

Foi isso que possibilitou o surgimento das aplicações web modernas.

---

# O significado do nome

O nome pode parecer estranho hoje.

```
XML + HTTP + Request
```

Na época em que a API foi criada, XML era um formato muito utilizado para troca de dados.

Por isso o nome faz referência a XML.

Atualmente, JSON substituiu XML na maioria das aplicações modernas, mas o nome da API permaneceu o mesmo.

---

# Criando um XMLHttpRequest

Para criar uma requisição, primeiro instanciamos o objeto:

```jsx
const xhr = new XMLHttpRequest()
```

Esse objeto representa toda a comunicação HTTP.

A partir dele conseguimos:

- abrir conexões
- enviar dados
- receber respostas
- monitorar status
- detectar erros

---

# O método `.open()`

Depois de criar o objeto, precisamos configurar a requisição.

Isso é feito com `.open()`.

```jsx
xhr.open(
"GET",
"https://jsonplaceholder.typicode.com/users"
)
```

O método recebe principalmente:

```
método HTTP
URL da requisição
```

Nesse caso:

```
GET → buscar dados
```

A URL representa o endereço do servidor ou API.

---

# O método `.send()`

Após configurar a requisição, usamos:

```
xhr.send()
```

É nesse momento que a requisição realmente é enviada.

Muita gente pensa que `.open()` envia a requisição, mas não.

`.open()` apenas prepara a conexão.

Quem realmente inicia a comunicação HTTP é o `.send()`.

---

# Recebendo respostas

O servidor leva um certo tempo para responder.

Por isso precisamos definir uma função que será executada quando os dados chegarem.

Uma das formas mais simples é usando `onload`.

```
constxhr=newXMLHttpRequest()

xhr.open(
"GET",
"https://jsonplaceholder.typicode.com/users"
)

xhr.onload=function () {
console.log(xhr.responseText)
}

xhr.send()
```

Fluxo:

```
cria requisição
↓
configura URL
↓
envia HTTP request
↓
espera servidor responder
↓
executa onload
```

---

# Entendendo `responseText`

Quando a resposta chega, os dados ficam disponíveis em:

```
xhr.responseText
```

Isso representa o corpo da resposta em formato textual.

Exemplo:

```
[
  {
    "id":1,
    "name":"Leanne Graham"
  }
]
```

Mesmo sendo JSON, inicialmente tudo chega como texto.

---

# Convertendo JSON

Como a resposta chega em formato textual, normalmente precisamos converter para objeto JavaScript.

```
constdados=JSON.parse(xhr.responseText)

console.log(dados)
```

O `JSON.parse()` transforma texto JSON em objeto JavaScript real.

---

# Exemplo completo

```
constxhr=newXMLHttpRequest()

xhr.open(
"GET",
"https://jsonplaceholder.typicode.com/users"
)

xhr.onload=function () {
constusuarios=JSON.parse(xhr.responseText)

console.log(usuarios)
}

xhr.send()
```

Nesse exemplo:

1. o navegador cria a conexão
2. envia a requisição HTTP
3. espera a resposta
4. converte JSON
5. exibe os dados

---

# Requisições assíncronas

Por padrão, `XMLHttpRequest` funciona de maneira assíncrona.

Isso significa que o JavaScript não trava enquanto espera a resposta.

Exemplo:

```
console.log("Início")

constxhr=newXMLHttpRequest()

xhr.open(
"GET",
"https://jsonplaceholder.typicode.com/users"
)

xhr.onload=function () {
console.log("Resposta recebida")
}

xhr.send()

console.log("Fim")
```

Saída:

```
Início
Fim
Resposta recebida
```

A aplicação continua funcionando enquanto a requisição acontece em segundo plano.

---

# O evento `readystatechange`

Antes de `onload`, era muito comum usar:

```
xhr.onreadystatechange=function () {

}
```

Esse evento é executado sempre que o estado interno da requisição muda.

O XHR possui vários estados representados por `readyState`.

---

# Entendendo `readyState`

O `readyState` representa em qual etapa a requisição está.

Valores possíveis:

| Valor | Significado |
| --- | --- |
| `0` | requisição não inicializada |
| `1` | conexão aberta |
| `2` | headers recebidos |
| `3` | resposta sendo carregada |
| `4` | resposta concluída |

Por isso muitos códigos antigos fazem:

```
xhr.onreadystatechange=function () {
if (xhr.readyState===4) {
console.log(xhr.responseText)
  }
}
```

---

# Verificando status HTTP

Além do `readyState`, normalmente verificamos o status HTTP.

```
xhr.status
```

Exemplo:

```
200 → sucesso
404 → não encontrado
500 → erro interno
```

Código comum:

```
xhr.onreadystatechange=function () {
if (xhr.readyState===4) {
if (xhr.status===200) {
console.log(xhr.responseText)
    }
  }
}
```

---

# Por que XMLHttpRequest ficou famoso por ser “verboso”

Uma das grandes críticas ao XHR era a quantidade de código necessária para fazer algo relativamente simples.

Mesmo uma requisição básica exigia:

- criar objeto
- abrir conexão
- configurar callback
- verificar estado
- verificar status
- converter JSON
- tratar erros

Isso fazia o código crescer rapidamente.

---

# Enviando dados com POST

O XHR também permite enviar dados ao servidor.

```
constxhr=newXMLHttpRequest()

xhr.open("POST","https://api.com/usuarios")

xhr.setRequestHeader(
"Content-Type",
"application/json"
)

xhr.send(
JSON.stringify({
    nome:"Gabriel"
  })
)
```

Nesse caso:

```
POST → enviar dados
```

---

# O papel dos headers

Headers são metadados enviados na requisição.

Aqui:

```
xhr.setRequestHeader(
"Content-Type",
"application/json"
)
```

estamos informando ao servidor:

```
"os dados enviados estão em JSON"
```

---

# Tratamento de erros

XHR também possui eventos para falhas de rede.

```
xhr.onerror=function () {
console.log("Erro na requisição")
}
```

Isso captura erros relacionados à conexão.

---

# Atualizando HTML com XHR

Um dos usos mais comuns era atualizar partes da página dinamicamente.

HTML:

```
<divid="resultado"></div>
```

JavaScript:

```
constxhr=newXMLHttpRequest()

xhr.open(
"GET",
"https://jsonplaceholder.typicode.com/users"
)

xhr.onload=function () {
constusuarios=JSON.parse(xhr.responseText)

constdiv=document.getElementById("resultado")

usuarios.forEach((usuario) => {
div.innerHTML+=`
      <p>${usuario.name}</p>
    `
  })
}

xhr.send()
```

Sem reload da página.

Esse conceito foi revolucionário na época.

---

# Limitações do XMLHttpRequest

Apesar de extremamente importante, o XHR possui várias limitações.

A API ficou conhecida por:

```
sintaxe verbosa
código difícil de manter
muitos callbacks
tratamento complexo de estados
```

Em aplicações grandes, isso frequentemente gerava código confuso.

---

# O surgimento do `fetch`

Para simplificar tudo isso, surgiu a API `fetch`.

Comparação:

## XMLHttpRequest

```
constxhr=newXMLHttpRequest()

xhr.open("GET","/api")

xhr.onload=function () {
console.log(xhr.responseText)
}

xhr.send()
```

## Fetch

```
fetch("/api")
.then((resposta) =>resposta.json())
.then((dados) => {
console.log(dados)
  })
```

O código fica muito mais limpo.

---

# Relação entre XHR, AJAX e fetch

É importante entender a diferença:

```
AJAX → conceito
XMLHttpRequest → API antiga
fetch → API moderna
```

AJAX é a ideia de comunicação assíncrona.

XHR foi a principal ferramenta usada para isso durante muitos anos.

Hoje o `fetch` assumiu esse papel.

---

# Importância histórica do XMLHttpRequest

O `XMLHttpRequest` é uma das APIs mais importantes da história da web.

Foi ele que permitiu:

- Gmail moderno
- feeds infinitos
- chats em tempo real
- atualização dinâmica de interfaces
- aplicações web interativas

Sem XHR, a web moderna provavelmente teria evoluído de forma muito diferente.

Mesmo tendo sido parcialmente substituído pelo `fetch`, ele continua sendo uma peça histórica extremamente importante do desenvolvimento frontend.