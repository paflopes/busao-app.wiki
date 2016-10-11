# Web Scrapper

Os dados são extraídos por meio do script [scrapper.coffee](https://github.com/paflopes/busao-api/blob/master/src/scrapper/index.coffee).

O algoritmo de extração de dados é:

- Acessar a página de itinerários;
- Buscar todas as linhas de ônibus (número + nome);
- Para cada linha:
  - Acesse sua página de itinerário;
  - Extraia o caminho de ida;
  - Extraia o caminho de volta;
- Retorne a lista completa.

