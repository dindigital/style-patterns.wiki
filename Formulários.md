Inserir um [loading](http://preloaders.net/en/search/thin%20fading%20line) para que fique no lugar do botão de submit ao enviar o formulário. No exemplo a seguir, é só adicionar ao seu elemento a classe `.dd-load`, pois esta já está - ou pelo menos deveria estar - configurada com suas propriedades.

```html
  <span class="dd-load"></span>
```

Todo formulário deve ter mensagens de erro e sucesso. Você pode adicionar o seguinte HTML:

```html
  <span class"dd-error">Nome é obrigatório.</span>
  <span class"dd-success">Formulário enviado com sucesso.</span>
```

Para elementos de entrada, como `input`, `textarea` e etc. a classe `.dd-error` já está formatada para adicionar a cor vermelha na borda.

## Recaptcha

Independente se há ou não no layout, devemos **sempre** colocar antes do botão de envio do formulário um [Recaptcha](https://www.google.com/recaptcha/intro/index.html). Ele evita envio de spams e ataques.
