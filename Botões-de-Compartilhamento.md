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