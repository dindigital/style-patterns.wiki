Olá.

Nessa Wiki você encontrará informações sobre como se portar junto ao time _frontend_ da Din Digital, desde como escrever seu CSS e JS até quais padrões indicamos para escrita.

A maioria do conteúdo dessa wiki não é o **como** você vai fazer - tecnicamente - mas o que deve ser feito/levado em consideração no desenvolvimento.

**Lembrando que TODA sugestão é bem vinda.**

## CSS

Utilizamos o Sass na extensão `.scss` para escrita de CSS.

### Pré-processadores, Task runners e Mais

Utilizamos o [gulp](https://gulpjs.com/) quando o projeto é do zero - independente da tecnologia. Também trabalhamos com [webpack](https://webpack.js.org/) quando o projeto é Laravel, pois o framework já nos traz essa opção por default.

Em projetos antigos da Din Digital você poderá se deparar com ~~[grunt](https://gruntjs.com/)~~.

### Metodologias

Hoje utilizamos **[SMACSS](https://smacss.com/)** e **[BEM](http://getbem.com/introduction/)** para a escrita de CSS.

### Padrões de Nomenclatura

Geralmente nos deparamos com inclusões de códigos externos e, visando isso, padronizamos nomes de classes e IDs da seguinte forma:

```css
.dd-m-card {}
```

Onde _dd_ faz referência à Din Digital, _m_ significando Módulo, em SMACSS e _card_ é o seu módulo em si.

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

Você pode se sentir livre para utilizar ES6/7, desde use um transpiler/compiler, como o [Babel](https://babeljs.io/).

### Metodologias

[Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/) para aplicações Node.

### Angular/AngularJS

Indicamos impreterivelmente o padrão do [John Papa](https://github.com/johnpapa/angular-styleguide) para desenvolvimento JS com o framework.

Os pontos acima também servem para desenvolvimento de Apps com Ionic.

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

Contamos com o seu bom senso antes de botar a mão na massa.

## Pagespeed

Todo projeto deve ser desenvolvido visando uma boa nota no pagespeed. Muitos clientes levam isso em consideração. Recomendamos fortemente que seja sempre feita uma verificação quando um update for realizado e, em casos que o projeto estiver sendo desenvolvido do zero, que o time verifique constantemente a nota.

É muito mais fácil verificar o pagespeed em pequenas partes do que como um todo, ~~já dizia o grande filósofo Píton~~.

## O que todo projeto deve ter

A seguir, definimos alguns pontos que todo projeto deve ter quando falamos sobre desenvolvimento frontend.

- [O Que Todo Projeto Deve Ter](https://github.com/dindigital/style-patterns/wiki#o-que-todo-projeto-deve-ter)
- [Formulários](https://github.com/dindigital/style-patterns/wiki/Formul%C3%A1rios)
- [Conteúdo Relacionado](https://github.com/dindigital/style-patterns/wiki/Conte%C3%BAdo-Relacionado)
- [Botões de Compartilhamento](https://github.com/dindigital/style-patterns/wiki/Bot%C3%B5es-de-Compartilhamento)
- [Popups](https://github.com/dindigital/style-patterns/wiki/Popup)
- [Paginação](https://github.com/dindigital/style-patterns/wiki#pagina%C3%A7%C3%A3o)