# Tecnologias utilizadas

A stack de tecnologias utilizadas no _front-end_ são:

- Javascript ES6
- [React Native](https://facebook.github.io/react-native/docs/getting-started.html)
- [Redux](http://redux.js.org/)

E no _back-end_:

- [CoffeeScript](http://coffeescript.org/)
- [Express](http://expressjs.com/)
- [Cheerio](https://cheerio.js.org/)

## Justificativa das tecnologias

### Javascript ES6

Para a utilização do React Native é possível utilizar qualquer linguagem que compile para o Javascript, como CoffeeScript, TypeScript, etc. No entanto, como a biblioteca foi projetada para trabalhar com essa linguagem, decidi por mantê-la. Por exemplo, é possível criar códigos como esse utilizando o ES6:

```javascript
export default class Itinerario extends React.Component {

  constructor(props) {
    super(props);
  }

  render() {
    const header = (category) => (
      <View style={styles.headerContainer}>
        <Text style={styles.headerText}>{category.toUpperCase()}</Text>
      </View>
    );
```

Explicarei essa essa estrutura de tags dentro do código Javascript em breve.

### React Native

O _React_ é uma biblioteca criada pelo Facebook que implementa o View do MVC. Ela foi projetada para se obter uma melhor organização do código _front-end_. Tradicionalmente os arquivos são separados pelo tipo: css, javascript e html. O _React_, no entanto, organiza o código por lógica, ou seja, você pode colocar tags html dentro do javascript, criando assim um componente extremamente reutilizável.

O _React Native_ por sua vez, utiliza dos mesmos princípios mencionados acima para desenvolver aplicações móveis (iOS, Android). Os componentes implementados nessa biblioteca são vinculados a implementações nativas das respectivas plataformas. Isso permite utilizar conhecimentos prévios em Javascript para criar aplicativos com desempenho muito próximo a aplicações nativas e sem WebViews. O _React Native_ também é mantido pelo Facebook e utilizado em seus aplicativos móveis.

### Redux

O _Redux_ é utilizado para gerenciar o estado da aplicação. Atualmente no projeto ele está sendo utilizado para fazer a pesquisa nas linhas de ônibus e atualizar os dados nas telas.

![](http://busao.surge.sh/redux.png)

A ideia aqui é simplificar o gerenciamento dos estados da aplicação, tendo apenas uma "fonte de verdade" na aplicação, um estado global. As views emitem ações (_actions_), com os parâmetros necessários, como um texto em um campo _TextInput_, os _reducers_ contém a lógica a ser executada; eles aplicam as transformações necessárias com os parâmetros recebidos e modificam o estado global (_store_). E automaticamente as views renderizam os dados modificados.









