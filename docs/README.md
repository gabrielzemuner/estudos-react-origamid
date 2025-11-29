## useEffect

### 1. `useEffect` sem array de dependências

```jsx
useEffect(() => {
  console.log('teste');
});
```

- Roda após TODO render:
    - 1ª vez: depois do primeiro render (montagem).
    - Depois: a cada atualização do componente (se algum state/prop mudar).
- Então, se esse componente tiver algum `useState` e você ficar mudando o state, esse `useEffect` vai ser executado toda vez.

A regra é: Sem array de dependências → roda depois de <b>toda</b> renderização.

### 2. `useEffect` com array vazio `[]`

```jsx
useEffect(() => {
  console.log('teste');
}, []);
```

- Roda apenas 1 vez:
    - Depois do primeiro render (quando o componente monta).
- Não importa quantas vezes o componente atualizar depois, esse efeito não é reexecutado.

### 3. `useEffect` com dependências `[algumaCoisa]`

```jsx
const [contador, setContador] = useState(0);

useEffect(() => {
  console.log("Mudou o contador");
}, [contador]);
```

- Roda:
    - Depois do primeiro render.
    - E depois toda vez que `contador` mudar.

## Obs funções React

### ✅ Correto

```jsx
<button onClick={global.limparDados}>Limpar</button>
```

- Função por referência. “React, quando esse botão for clicado, chama essa função aqui: `global.limparDados`.”

### ✅ Também correto – passar uma função que chama outra

```jsx
<button onClick={() => global.limparDados()}>Limpar</button>
```

- “React, quando esse botão for clicado, chama essa função anônima.
Dentro dela, eu chamo `global.limparDados()`.”

### ⛔ Erro

```jsx
<button onClick={global.limparDados()}>Limpar</button>
```

- A função roda na hora da renderização e não no clique. 


### Função com argumentos -> precisa da arrow

```jsx
<button onClick={() => global.apagarItem(id)}>
  Apagar {id}
</button>
```

### ⛔ Função com parâmetros direto, Errado

```jsx
// ERRADO!! chamaria imediatamente
<button onClick={global.apagarItem(id)}>Apagar</button>
```

## Spread

- spread consegue espalhar todas as chaves de um objeto como props
- pra cada chave do objeto, ele cria uma prop com o mesmo nome

Exemplo objeto:
```jsx
const produto = {
  nome: "Notebook",
  propriedades: ["16gb ram", "512gb"],
  preco: 5000,
  emEstoque: true,
};
```

Então:
```jsx
<Produto {...produto} />
```

vira:
```jsx
<Produto
  nome="Notebook"
  propriedades={["16gb ram", "512gb"]}
  preco={5000}
  emEstoque={true}
/>
```

Essa outra forma também funciona, escrevendo manualmente cada prop
```jsx
<Produto
  key={produto.nome}
  nome={produto.nome}
  propriedades={produto.propriedades}
/>
```


Exemplo arquivo `0212-desafio-componentes.jsx`
```jsx
{produtos.map((produto) => (
  // Jeito 1:
  // <Produto key={produto.nome} nome={produto.nome} propriedades={produto.propriedades} />

  // Jeito 2:
  <Produto key={produto.nome} {...produto} />
))}

const Produto = ({ nome, propriedades }) => {
  // ...
};
```