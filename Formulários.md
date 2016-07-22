Inserir um [loading](http://preloaders.net/en/search/thin%20fading%20line) para que fique no lugar do botão de submit ao enviar o formulário. No exemplo a seguir, é só adicionar ao seu elemento as classes `fa fa-spin` e em seguida escolher qual símbolo de loading no [Font Awesome](https://fortawesome.github.io/Font-Awesome/icons/), pois o projeto já está - ou pelo menos deveria estar - configurado com suas propriedades.

```html
  <span class="fa fa-spin"></span>
```

Todo formulário deve ter mensagens de erro e sucesso. Você pode adicionar o seguinte HTML:

```html
  <span class"dd-error">Nome é obrigatório.</span>
  <span class"dd-success">Formulário enviado com sucesso.</span>
```

Para elementos de entrada, como `input`, `textarea` e etc. a classe `.dd-error` já está formatada para adicionar a cor vermelha na borda.

## Recaptcha

Independente se há ou não no layout, devemos **sempre** colocar antes do botão de envio do formulário um [Recaptcha](https://www.google.com/recaptcha/intro/index.html). Ele evita envio de spams e ataques.

<iframe height='265' scrolling='no' src='//codepen.io/iammrdollar/embed/PzWRrd/?height=265&theme-id=0&default-tab=css,result&embed-version=2' frameborder='no' allowtransparency='true' allowfullscreen='true' style='width: 100%;'>See the Pen <a href='http://codepen.io/iammrdollar/pen/PzWRrd/'>Material Design Form Input</a> by iammrdollar (<a href='http://codepen.io/iammrdollar'>@iammrdollar</a>) on <a href='http://codepen.io'>CodePen</a>.
</iframe>