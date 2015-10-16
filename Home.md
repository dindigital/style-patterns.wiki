# Din Style and Patterns

Padrões frontend dos ambientes da Din Digital.

SASS, Grunt/Gulp, HTML5, Microdata, WAI ARIA, Laravel Framework e outras tecnologias já estão padronizadas, por isso não serão abordadas nesse documento.

1. [O que todo projeto deve ter](https://gist.github.com/nncl/a2da2e383d491b8ff02d#o-que-todo-projeto-deve-ter)
  1. [Checklist](https://gist.github.com/nncl/a2da2e383d491b8ff02d#checklist)
  2. [Formulários](https://gist.github.com/nncl/a2da2e383d491b8ff02d#formulários)
  3. [Conteúdo relacionado](https://gist.github.com/nncl/a2da2e383d491b8ff02d#conteúdo-relacionado)
2. [Guideline](https://gist.github.com/nncl/a2da2e383d491b8ff02d#guideline)
  1. [CSS](https://gist.github.com/nncl/a2da2e383d491b8ff02d#css)
    1. [Padrão de nomenclatura classes](https://gist.github.com/nncl/a2da2e383d491b8ff02d#padrão-de-nomenclatura-classes)
    2. [Centralizando conteúdo](https://gist.github.com/nncl/a2da2e383d491b8ff02d#centralizando-conteúdo)
  2. [JS](https://gist.github.com/nncl/a2da2e383d491b8ff02d#js)
    1. [Botões de compartilhamento](https://gist.github.com/nncl/a2da2e383d491b8ff02d#botões-de-compartilhamento)
  3. [HTML](https://gist.github.com/nncl/a2da2e383d491b8ff02d#html)
  
## O que todo projeto deve ter

Independente de estar ou não no arquivo enviado pelo designer, os projetos devem ter:

### Checklist:

#### Formulários
- [ ] Mensagem de erro
- [ ] Mensagem de sucesso ou página de sucesso
  - A utilização de uma página de sucesso é recomenda para projetos que pretendem criar campanhas usando Google Analytics
- [ ] Loading que deverá substituir o botão de enviar quando o formulário for enviado

#### Conteúdos Relacionados
  - [ ] Loading
  - [ ] Paginação ou Slider

### Formulários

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

### Conteúdo Relacionado

Todo conteúdo relacionado deve ser assíncrono, e por isso deve também possuir um loading. Adicione a classe `dd-load` em seu elemento - de preferência um `<span>`.

=======
=======

## Guideline

Classes que você pode e deve utilizar. [Framework](https://github.com/nncl/Din-CSS-Framework) em construção.

### CSS

#### Padrão de nomenclatura classes

Todos as classes começam com `dd`, então se você pegar um projeto - desde que não seja antigo - e se deparar com algumas classes começando com `dd` e outras não, saiba que a Din passou somente onde há o padrão. Exemplo de sintaxe de classe padronizada:

```css
.dd-container {
  /* ... */
}
```

Em uma estrutura:

```html
<p class="dd-title"><?php echo $name ?></p>
```

#### Centralizando conteúdo

Para centralizar um texto - `p`, `span` - ou todo o conteúdo dentro de uma `div`, por exemplo, adicione a classe `.dd-tcenter`. Exemplo:

```html
<p class="dd-tcenter"></p>

<div class="dd-tcenter">
  <p>Peladin</p>
</div>
```

Agora, se você quer centralizar uma tag cujo `display` por default é `block`, você pode usar a classe `dd-fcenter`. Exemplo:

```html
<img itemprop="image" src="http://lorempixel.com/100/100/sports/" class="dd-fcenter" />
```

### JS 

#### Botões de compartilhamento

Em páginas como de postagem normalmente existem as opções de compartilhamento, com os botões do Facebook, Twitter e Google Plus. Seguindo o padrão Din, ao clicar em um desse botões devemos abrir a página de compartilhamento em uma nova janela, mas ainda dentro da mesma página.

A seguir, um padrão de botões de compartilhamento e após o script JS para a funcionalidade da nova janela.

```html
<nav role="navigation">
  <ul class="dd-socials normal">
    <li>
      <a itemprop="sameAs" href="https://www.facebook.com/sharer/sharer.php?u=[[LINK HERE]]" title="Facebook" class="dd-facebook dd-relative dd-share">
        <i class="fa fa-facebook"></i>
        <i class="dd-icon-item"></i>
      </a>
    </li>

    <li>
      <a itemprop="sameAs" href="https://twitter.com/share?url=[[LINK HERE]]" title="Twitter" class="dd-twitter dd-relative dd-share">
        <i class="fa fa-twitter"></i>
        <i class="dd-icon-item"></i>
      </a>
    </li>

    <li>
      <a itemprop="sameAs" href="https://plus.google.com/share?url=[[LINK HERE]]" title="Google Plus" class="dd-google-plus dd-relative dd-share">
        <i class="fa fa-google-plus"></i>
        <i class="dd-icon-item"></i>
      </a>
    </li>
  </ul>
</nav>
```

E o JS:

```javascript
$public.share = function() {
  $('.dd-share').on("click", function (e) {
    e.preventDefault();
    var t = 640, n = 300, r = screen.width / 2 - t / 2, i = screen.height / 2 - n / 2;
    window.open($(this).attr("href"), "popup", "width=" + t + ",height=" + n + ",top=" + i + ",left=" + r);
  });
}
```