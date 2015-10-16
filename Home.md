# Din Style and Patterns

Padrões frontend dos ambientes da Din Digital.

SASS, Grunt/Gulp, HTML5, Microdata, WAI ARIA, Laravel Framework e outras tecnologias já estão padronizadas, por isso não serão abordadas nesse documento.

1. [O que todo projeto deve ter](https://gist.github.com/nncl/a2da2e383d491b8ff02d#o-que-todo-projeto-deve-ter)
  1. [Checklist](https://gist.github.com/nncl/a2da2e383d491b8ff02d#checklist)
  2. [Formulários](https://github.com/dindigital/style-patterns/wiki/Formul%C3%A1rios)
  3. [Conteúdo relacionado](https://github.com/dindigital/style-patterns/wiki/Conte%C3%BAdo-Relacionado)
2. [Guideline](https://gist.github.com/nncl/a2da2e383d491b8ff02d#guideline)
  1. [CSS](https://gist.github.com/nncl/a2da2e383d491b8ff02d#css)
    1. [Padrão de nomenclatura classes](https://gist.github.com/nncl/a2da2e383d491b8ff02d#padrão-de-nomenclatura-classes)
    2. [Centralizando conteúdo](https://gist.github.com/nncl/a2da2e383d491b8ff02d#centralizando-conteúdo)
  2. [JS](https://gist.github.com/nncl/a2da2e383d491b8ff02d#js)
    1. [Botões de compartilhamento](https://github.com/dindigital/style-patterns/wiki/Bot%C3%B5es-de-Compartilhamento)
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

#### Footer fixo no final da página