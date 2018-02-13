Tudo - ou a maioria - do que precisamos saber para desenvolver um app. Aqui você encontrará informações para upload de apps nas lojas: o que precisamos que o cliente nos informe e o que precisamos desenvolver.

* [Plataformas e Versões](https://github.com/dindigital/style-patterns/wiki/Aplicativos#plataformas-e-vers%C3%B5es)
* [Bundle ID](https://github.com/dindigital/style-patterns/wiki/Aplicativos#bundle-id)
* [Informações para as Lojas](https://github.com/dindigital/style-patterns/wiki/Aplicativos#informa%C3%A7%C3%B5es-para-as-lojas)
* [Para Desenvolvimento](https://github.com/dindigital/style-patterns/wiki/Aplicativos#para-desenvolvimento) 
  * [Ícone e Splashscreen](https://github.com/dindigital/style-patterns/wiki/Aplicativos#%C3%8Dcone-e-splashscreen)
* [Publicando o App](https://github.com/dindigital/style-patterns/wiki/Aplicativos/_edit#publicando-o-app)
  * [Antes de Publicar um App](https://github.com/dindigital/style-patterns/wiki/Aplicativos#antes-de-publicar-um-app)
  * [Após Publicar um App](https://github.com/dindigital/style-patterns/wiki/Aplicativos#ap%C3%B3s-publicar-um-app)

## Plataformas e Versões

Antes do projeto começar, temos que definir em quais plataformas o app será desenvolvido. Após essa definição, é necessário deixar claro - **inclusive em contrato** - a partir de qual versão o app terá suporte.

É válido salientar que isso depende de um estudo de público, como é feito geralmente com sites vs navegadores.

Óbviamente o time de desenvolvimento **precisa** ajudar o cliente a tomar essa decisão e também informá-lo dessa questão e o que podemos fazer/indicar por ele.

É obrigação do time se atender às novidades de desenvolvimento de aplicativos.

## Bundle ID

É de extrema importância que o cliente já tenha o domínio oficial do site de seu app. Um **Bundle ID** é a identificação do aplicativo na loja, ou seja, caso já exista um aplicativo com um domínio especificado, na hora de realizar o upload pra loja é retornado um erro.

O Bundle ID é o contrário de um domínio oficial, ex:

```javascript
nome.dindigital.com.br // Site
br.com.dindigital.nome // App bundle ID
```

## Informações para as Lojas

Para subirmos o app nas lojas, precisamos de algumas informações:

- Nome do aplicativo
- Breve descrição
- Descrição completa
- Ícone 512x512
- Ícone 1024x1024
- Gráfico de recursos 1024x500
- Screenshots Android, gráfico de recursos e [mais](https://support.google.com/googleplay/android-developer/answer/1078870)
- Screenshots Apple de acordo com a [guideline oficial](http://help.apple.com/itunes-connect/developer/#/dev910472ff2)
- Categoria
- Subcategoria
- Site
- E-mail de contato
- URL política de privacidade
- URL do site do APP

## Para Desenvolvimento

Se o app for integrado com algum serviço, precisaremos do acesso de desenvolvedor. Ex: Google Project, One Signal, Facebook, etc.

### Ícone e Splashscreen

Precisamos do [ícone](http://code.ionicframework.com/resources/icon.psd) e do [splashscreen](http://code.ionicframework.com/resources/splash.psd) [de acordo com a doc oficial do Ionic](https://ionicframework.com/docs/cli/cordova/resources/). 

Obs: De prefência os arquivos `.pds` vetorizados.

## Publicando o App

Infos antes e depois de realizar o upload do app na loja.

### Antes de Publicar um App

- [ ] Verificar se os _capabilities_ do app estão selecionados
- [ ] Verificar versão do aplicativo
- [ ] Verificar demais informações do arquivo de configuração
- [ ] Verificar se **todas** as informações necessárias para executar o aplicativo em desenvolvimento estão no `readme.md`
- [ ] Adicionar testers em beta
- [ ] **TESTAR O APP EM BETA** antes de publicar em produção

### Após Publicar um App

- [ ] Verificar na loja se o aplicativo possui todas as informações obrigatórias preenchidas
