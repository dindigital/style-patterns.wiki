# Din Style and Patterns

Padrões frontend dos ambientes da Din Digital.

SASS, Grunt/Gulp, HTML5, Microdata, WAI ARIA, Laravel Framework e outras tecnologias já estão padronizadas, por isso não serão abordadas nesse documento.

1. [O que todo projeto deve ter]()
  1. [Checklist](https://github.com/dindigital/style-patterns/wiki#checklist)
    1. [Formulários](https://github.com/dindigital/style-patterns/wiki/Formul%C3%A1rios)
    2. [Conteúdo relacionado](https://github.com/dindigital/style-patterns/wiki/Conte%C3%BAdo-Relacionado)
    3. [Paginação](https://github.com/dindigital/style-patterns/wiki#pagina%C3%A7%C3%A3o)
    4. [Página de Erro - 404](https://github.com/dindigital/style-patterns/wiki#p%C3%A1gina-de-erro---404)
    5. [Telefone](https://github.com/dindigital/style-patterns/wiki#telefone)
    6. [Tratamento de CK](https://github.com/dindigital/style-patterns/wiki#tratamento-de-ck)
  2. [Paginação](https://github.com/dindigital/style-patterns/wiki#pagina%C3%A7%C3%A3o)
2. [Guideline](https://github.com/dindigital/style-patterns/wiki#guideline)
  1. [CSS](https://github.com/dindigital/style-patterns/wiki#css)
    1. [Padrão de nomenclatura classes](https://github.com/dindigital/style-patterns/wiki#padr%C3%A3o-de-nomenclatura-classes)
    2. [Centralizando conteúdo](https://github.com/dindigital/style-patterns/wiki#centralizando-conte%C3%BAdo)
    4. [Escondendo elementos](https://github.com/dindigital/style-patterns/wiki#escondendo-elementos)
    5. [Popup](https://github.com/dindigital/style-patterns/wiki/Popup)
  2. [JS]()
    1. [Botões de compartilhamento](https://github.com/dindigital/style-patterns/wiki/Bot%C3%B5es-de-Compartilhamento)
    2. [Banners](https://github.com/dindigital/style-patterns/wiki#banners)
  3. [HTML]()
  
## O que todo projeto deve ter

Independente de estar ou não no arquivo enviado pelo designer, os projetos devem ter:

### README

**TODO** projeto, sem exceção, deve conter um arquivo `readme.md` especificando informações de instalação de projeto, acesso ao servidor - quando necessário - e outras informações relevantes para setar o ambiente tanto localmente quanto online.

### Checklist:

#### Formulários
Exemplo [aqui](http://nncl.github.io/Din-Style/#forms).

- [ ] Mensagem de erro
- [ ] Mensagem de sucesso ou página de sucesso
  - A utilização de uma página de sucesso é recomenda para projetos que pretendem criar campanhas usando Google Analytics
- [ ] Loading que deverá substituir o botão de enviar quando o formulário for enviado
- [ ] [Google Recaptcha](https://www.google.com/recaptcha/intro/index.html)

#### Conteúdos Relacionados
  - [ ] Loading
  - [ ] Paginação ou Slider

### Paginação
A paginação deve seguir o padrão Laravel e bootstrap. Você pode ver um exemplo [aqui](http://nncl.github.io/Din-Style/#pagination).

### Página de Erro - 404
Todos os projetos devem possuir exemplo de página de erro. Na base de um projeto Laravel há um exemplo - `404.blade.php` no diretório `./resources/views`.

### Telefone
O `href` de tags `a` de telefones devem possuir a seguinte estrutra:

```html
<a href="tel:01144444444">(11) 4444-4444</a>
```

### Tratamento de CK

Toda área de conteúdo dos sites devem ser tratados com a [seguinte estrutura](https://github.com/dindigital/style-patterns/wiki/Estrutura-de-CK).

## Guideline

### CSS

#### Padrão de nomenclatura classes

Todos as classes começam com `dd`, então se você pegar um projeto - desde que não seja antigo - e se deparar com algumas classes começando com `dd` e outras não, saiba que a Din passou somente onde há o padrão. Exemplo de sintaxe de classe padronizada:

```css
.dd-l-container {
  /* ... */
}
```

Em uma estrutura:

```html
<p class="dd-m-title"><?php echo $name ?></p>
```

**Obs**: utilizamos as metodologias SMACSS e BEM para a escrita CSS.

#### Footer fixo no final da página

O rodapé principal deverá sempre ser fixo no fim da página.

#### Banners

A maioria dos projetos utilizam o [BX Slider](http://bxslider.com). Se você precisa criar um slider com breakpoints, indicamos o [Slick](https://github.com/kenwheeler/slick/).

Nos botões de anterior e próximo, devemos tratar o seguinte fluxo:

Caso o tempo de transição entre os banners seja de 5000ms, se o usuário clicar em algum botão em 4000ms, o tempo é resetado. Com isso não teremos problemas de mudar o banner e ele automaticamente avançar para o próximo.

Exemplo de código - BX Slider:

```js
onSlideAfter: function() {
  mainSlider.stopAuto();
  mainSlider.startAuto();
}
```

## SEO / PageSpeed

Todo projeto deve ser desenvolvido visando uma boa nota no pagespeed. Muitos clientes levam isso em consideração. Recomendamos fortemente que seja sempre feita uma verificação quando um update for realizado e, em casos que o projeto estiver sendo desenvolvido do zero, que o time verifique constantemente a nota. 

É muito mais fácil verificar o pagespeed em pequenas partes do que como um todo, ~~já dizia o grande filósofo Píton~~.