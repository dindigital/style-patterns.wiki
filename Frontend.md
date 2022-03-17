Olá.

Nessa Wiki você encontrará informações sobre como se portar junto ao time _frontend_ da Din Digital, desde como escrever seu CSS e JS até quais padrões indicamos para escrita.

A maioria do conteúdo dessa wiki não é o **como** você vai fazer - tecnicamente - mas o que deve ser feito/levado em consideração no desenvolvimento.

**Lembrando que TODA sugestão é bem vinda.**

## HTML

### Metodologias

Hoje utilizamos **[SMACSS](https://smacss.com/)** e **[BEM](http://getbem.com/introduction/)** para a escrita de CSS.

Para mais informações, consulte a [discussão](https://gist.github.com/kvnol/0f3ce5c032dc7974a62e757055ffc969) da equipe sobre o alinhamento de escrita.

### Prefixos

Geralmente nos deparamos com inclusões de códigos externos e, visando isso, padronizamos nomes de classes e IDs da seguinte forma:

```scss
.l-header {}
.m-card {}
```

Caso encontre o prefixo _dd_, ele faz referência à Din Digital, _m_ significando Módulo, em SMACSS e _card_ é o seu módulo em si, e é encontrado em projetos antigos.

### Blocos

Tentar sempre utilizar o bloco com apenas um única palavra, mas se passar separar palavras por hífen.

### Elementos

Da forma padrão do BEM, utilizamos o elemento separado do bloco com dois underlines:

```html
<a class="l-header__logo" href="/"></a>
```

### Modificadores

Reduzimos a escrita e repetição de texto original do BEM e os modificadores são escritos apenas com os dois hífens:

```html
<button class="dd-m-button --filled --primary">
```
### Utilitários

#### Spacers

Muitas vezes utilizar margens fixas em módulos/seções podem causar problemas, principalmente se os espaçamentos não estiverem padronizados. Por isso recomenda-se utilizar um `spacer`. [Exemplo no Codepen](https://codepen.io/kvnol/pen/MWONGQm).

Utilizado principalmente nos projetos da Giungla, o [Carrefour Property possui o spacer em todo o site](https://carrefourproperty-dev.cloud.carrefour.com.br/).

## CSS

Utilizamos o Sass na extensão `.scss` para escrita de CSS.

### Pré-processadores, Task runners e Mais

Utilizamos o [gulp](https://gulpjs.com/) quando o projeto é do zero - independente da tecnologia - ou o Sass puro. Também trabalhamos com [webpack](https://webpack.js.org/) quando o projeto é Laravel, pois o framework já nos traz essa opção por default.

Em projetos antigos da Din Digital você poderá se deparar com ~~[grunt](https://gruntjs.com/)~~.

### Aninhamento

Podemos e é indicado pelo [Sass](https://sass-lang.com/) não passar de 4 aninhamentos, mas conseguimos até 3, certo?!

Os pontos acima também servem para desenvolvimento de Apps com Ionic.

## JS

Trabalhamos com funções [auto invocadas](https://sarfraznawaz.wordpress.com/2012/01/26/javascript-self-invoking-functions/), ex:

```javascript

(function(){
 // some code…
})();

```

Também declaramos variáveis públicas e privadas, visando o reaproveitamento de módulos entre páginas do site. Ex:

```javascript
var $private = {};
var $public = {};
```

Temos um arquivo [exemplo](https://gist.github.com/nncl/73530059c8a2b7b17748) que você pode startar.

Também visamos o aproveitamento de módulos da aplicação, ou seja, quanto mais modularizado, melhor.

### ES (x)

Você pode se sentir livre para utilizar ES6/7, desde que use um transpiler/compiler, como o [Babel](https://babeljs.io/).

### Metodologias

[Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/) para aplicações Node.JS.

Como sempre, estamos abertos a novas ideias.

### Angular

Indicamos impreterivelmente o padrão do [John Papa](https://github.com/johnpapa/angular-styleguide) para desenvolvimento JS com o framework.

Os pontos acima também servem para desenvolvimento de Apps com Ionic.

### Sliders

Indicamos o [Swiper](https://swiperjs.com/) para criação de sliders, carrosséis e outros.

## Acessibilidade

Na [discussão na talk de fronts](https://app.asana.com/0/1200333871087173/1200783516936692) discutimos sobre sobre o [documento completo e extenso sobre normas para as leis de acessibilidade](http://emag.governoeletronico.gov.br/) que governo criou.

### Checklist

Importante também utilizar o [Checklist da The A11Y Project](https://www.a11yproject.com/checklist/) enquanto desenvolvemos alguma aplicação.

### Axe DevTools

A [Axe DevTools é uma extensão Chrome](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd) para validar pontos de acessibilidade. Além desse, a [W3 recomenda diversos outros validadores](https://www.w3.org/WAI/ER/tools/).

## Concatenação e Minificação de Assets

Em geral, podemos **concatenar** e **minificar** os assets de uma aplicação em:

2 arquivos - para libs externas:

- `vendor.js`
- `vendor.css`

1 arquivo - para toda a aplicação, visando reaproveitamento de código/módulos:

- `app.js`
- `app.css`

E 1 arquivo para a página atual, e.x.:

- `contact.js`
- `contact.css`

Reforçamos que existem ocasiões onde não vale a pena fazer essa separação. Pense no seguinte cenário: na página de **contato** utilizamos uma **lib externa** para envio de formulário, e essa lib é usada somente nessa página. Nesse caso, podemos verificar o tamanho dessa lib e, se for pequena **como o projeto**, não vemos problemas em deixa-la em `vendor.js/css`, entretanto se a lib for grande e o projeto também, recomendamos fortemente a inclusão do arquivo em `contact.js/css`.

Contamos com o seu bom senso antes de botar a mão na massa, por isso, converse com a equipe em caso de dúvidas, sugestões, etc.

## Pagespeed

Todo projeto deve ser desenvolvido visando uma boa nota no pagespeed. Muitos clientes levam isso em consideração. Recomendamos fortemente que seja sempre feita uma verificação quando um update for realizado e, em casos que o projeto estiver sendo desenvolvido do zero, que o time verifique constantemente a nota.

É muito mais fácil verificar o pagespeed em pequenas partes do que como um todo.

## Mais

[Aqui](https://github.com/dindigital/style-patterns/wiki#padr%C3%B5es-de-desenvolvimento) você encontra dicas de como seguir no desenvolvimento de módulos e como testar a parte de front de um site.
