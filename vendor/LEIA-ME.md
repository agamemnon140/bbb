# vendor

Cópias, em versão fixa, das três bibliotecas que o app carrega. Vêm dos pacotes oficiais do npm,
sem alteração. Licença MIT nas três.

| Arquivo | Pacote e versão | Arquivo dentro do pacote | SHA-256 |
|---|---|---|---|
| `react-18.3.1.production.min.js` | `react` 18.3.1 | `umd/react.production.min.js` | `d949f1c3687aedadcedac85261865f29b17cd273997e7f6b2bfc53b2f9d4c4dd` |
| `react-dom-18.3.1.production.min.js` | `react-dom` 18.3.1 | `umd/react-dom.production.min.js` | `35f4f974f4b2bcd44da73963347f8952e341f83909e4498227d4e26b98f66f0d` |
| `babel-standalone-7.29.21.min.js` | `@babel/standalone` 7.29.21 | `babel.min.js` | `d3b11499d7ca53b34b456012c2d599395661e1bdfc36fdc15a5a84b551aa5828` |

Antes o app pedia `react@18` e `@babel/standalone`, sem versão, ao unpkg. O Babel "sem versão" já
tinha passado sozinho da linha 7 para a 8.

Para atualizar uma biblioteca: baixar a versão nova do npm, trocar o arquivo aqui, acertar o nome
em `index.html` e em `sw.js`, e subir a versão do cache em `sw.js`.
