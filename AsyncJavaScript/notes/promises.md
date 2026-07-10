# Promises

## Promises em JavaScript

Promises são uma forma de lidar com **operações assíncronas** em JavaScript de maneira mais organizada e previsível. Elas surgiram para resolver problemas comuns do uso de callbacks, como o famoso *callback hell* (código aninhado e difícil de manter).

Uma Promise representa um valor que pode estar disponível **agora, no futuro ou nunca**.

## A ideia central

Uma Promise é um objeto que encapsula o resultado de uma operação assíncrona. Ela pode estar em um de três estados:

- **pending** (*pendente*): ainda não terminou;
- **fulfilled** (*resolvida*): terminou com sucesso;
- **rejected** (*rejeitada*): terminou com erro.

Uma vez resolvida ou rejeitada, ela não muda mais de estado.

## Criando uma Promise

Você pode criar uma Promise manualmente usando o construtor:

```js
const promessa = new Promise((resolve, reject) => {
  const sucesso = true;

  if (sucesso) {
    resolve("Deu certo!");
  } else {
    reject("Deu erro!");
  }
});
```

Aqui:

- `resolve` indica sucesso;
- `reject` indica erro.

## Consumindo uma Promise (`then` e `catch`)

Para usar o resultado de uma Promise, você encadeia métodos:

```js
promessa
  .then(resultado => {
    console.log(resultado);
  })
  .catch(erro => {
    console.log(erro);
  });
```

- `.then()` executa quando a Promise é resolvida;
- `.catch()` executa quando a Promise é rejeitada.

## Exemplo com tempo (simulando assincronicidade)

```js
function esperar(ms) {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Terminou!");
    }, ms);
  });
}

esperar(2000).then(msg => console.log(msg));
```

Aqui, a Promise é resolvida após 2 segundos.

## Encadeamento de Promises

```js
esperar(1000)
  .then(() => {
    console.log("1 segundo");
    return esperar(1000);
  })
  .then(() => {
    console.log("2 segundos");
    return esperar(1000);
  })
  .then(() => {
    console.log("3 segundos");
  });
```

Cada chamada a `.then()` retorna uma nova Promise.

## Tratamento de erros

Se qualquer etapa falhar, o erro será encaminhado para o `catch`:

```js
Promise.reject("Erro!")
  .then(() => console.log("Nunca executa"))
  .catch(err => console.log(err));
```

Também é possível lançar exceções:

```js
esperar(1000)
  .then(() => {
    throw new Error("Algo deu errado");
  })
  .catch(err => {
    console.log("Erro capturado:", err.message);
  });
```

## `finally`

Executa independentemente de sucesso ou erro:

```js
promessa
  .then(res => console.log(res))
  .catch(err => console.log(err))
  .finally(() => console.log("Finalizado"));
```

## `Promise.resolve()`

Cria uma Promise já resolvida:

```js
Promise.resolve("Tudo certo")
  .then(resultado => {
    console.log(resultado);
  });
```

## `Promise.reject()`

Cria uma Promise já rejeitada:

```js
Promise.reject("Falha")
  .catch(erro => {
    console.log(erro);
  });
```

## Métodos utilitários

### `Promise.all()`

Executa várias Promises em paralelo e espera todas:

```js
Promise.all([
  esperar(1000),
  esperar(2000),
  esperar(3000)
]).then(() => console.log("Todas terminaram"));
```

Se uma falhar, o resultado total será rejeitado.

### `Promise.race()`

Retorna a primeira Promise que terminar:

```js
Promise.race([
  esperar(1000),
  esperar(2000)
]).then(() => console.log("A mais rápida venceu"));
```

### `Promise.allSettled()`

Espera todas, mesmo que algumas falhem:

```js
Promise.allSettled([
  Promise.resolve("ok"),
  Promise.reject("erro")
]).then(console.log);
```

## Relação com `async/await`

Promises são a base do `async/await`, que é apenas uma sintaxe mais limpa para código assíncrono.

```js
async function executar() {
  const resultado = await esperar(1000);
  console.log(resultado);
}
```

Isso é equivalente a:

```js
esperar(1000).then(console.log);
```

## Por que usar Promises?

- Evitam aninhamento excessivo de callbacks;
- Facilitam leitura e manutenção;
- Melhoram o tratamento de erros;
- Permitem compor operações assíncronas.

## Conclusão

Promises são a base da programação assíncrona moderna em JavaScript. Elas representam operações futuras e permitem trabalhar com resultados de forma organizada, previsível e encadeável.

Mesmo que você use `async/await` no dia a dia, entender Promises é essencial, pois é nelas que todo o mecanismo se apoia.