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

Para a utilização do React Native é possível utilizar qualquer linguagem que compile para o Javascript, como CoffeeScript, TypeScript, etc. No entanto, como o framework foi projetado para trabalhar com essa linguagem, decidi por mantê-la. Por exemplo, é possível criar códigos como esse utilizando o ES6:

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

