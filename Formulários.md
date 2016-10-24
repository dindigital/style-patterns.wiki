## Padrões de Formulários

**ANTES DE TUDO**, clique [aqui](https://www.youtube.com/watch?v=uOwjDI4ZJ6E) e confira a forma de criarmos um formulário de contato padrão DIN :)

## Loading

Inserir um [loading](http://preloaders.net/en/search/thin%20fading%20line) para que fique no lugar do botão de submit ao enviar o formulário. No exemplo a seguir, é só adicionar ao seu elemento as classes `fa fa-spin` e em seguida escolher qual símbolo de loading no [Font Awesome](https://fortawesome.github.io/Font-Awesome/icons/), pois o projeto já está - ou pelo menos deveria estar - configurado com suas propriedades.

```html
  <span class="fa fa-spin"></span>
```

## Mensagens de retorno

Todo formulário deve ter mensagens de erro e sucesso. Você pode adicionar o seguinte HTML:

```html
  <span class"dd-error">Nome é obrigatório.</span>
  <span class"dd-success">Formulário enviado com sucesso.</span>
```

Para elementos de entrada, como `input`, `textarea` e etc. a classe `.dd-error` já está formatada para adicionar a cor vermelha na borda.

## Recaptcha

Independente se há ou não no layout, devemos **sempre** colocar antes do botão de envio do formulário um [Recaptcha](https://www.google.com/recaptcha/intro/index.html). Ele evita envio de spams e ataques.