Tudo - ou a maioria - do que precisamos saber para desenvolver um app. Aqui você encontrará informações para upload de apps nas lojas: o que precisamos que o cliente nos informe e o que precisamos desenvolver.

* [Desenvolvimento & Informações do Projeto](https://github.com/dindigital/style-patterns/wiki/Aplicativos#desenvolvimento--informa%C3%A7%C3%B5es-do-projeto)
* [Plataformas e Versões](https://github.com/dindigital/style-patterns/wiki/Aplicativos#plataformas-e-vers%C3%B5es)
* [Versão de Suporte de Apps por Release](https://github.com/dindigital/style-patterns/wiki/Aplicativos#vers%C3%A3o-de-suporte-de-aplicativo-por-release)
* [Bundle ID](https://github.com/dindigital/style-patterns/wiki/Aplicativos#bundle-id)
* [Informações para as Lojas](https://github.com/dindigital/style-patterns/wiki/Aplicativos#informa%C3%A7%C3%B5es-para-as-lojas)
* [Para Desenvolvimento](https://github.com/dindigital/style-patterns/wiki/Aplicativos#para-desenvolvimento) 
  * [Ícone e Splashscreen](https://github.com/dindigital/style-patterns/wiki/Aplicativos#%C3%8Dcone-e-splashscreen)
  * [i18n](https://github.com/dindigital/style-patterns/wiki/Aplicativos/_edit#internacionaliza%C3%A7%C3%A3o)
* [Notificações](#notificações)
* [Publicando o App](https://github.com/dindigital/style-patterns/wiki/Aplicativos/_edit#publicando-o-app)
  * [Antes de Publicar um App](https://github.com/dindigital/style-patterns/wiki/Aplicativos#antes-de-publicar-um-app)
  * [Após Publicar um App](https://github.com/dindigital/style-patterns/wiki/Aplicativos#ap%C3%B3s-publicar-um-app)

## Desenvolvimento & Informações do Projeto

Obtenha informações do projeto no arquivo `readme.md` da raíz do repositório.

É responsabilidade do time de desenvolvimento criar e atualizar conforme demanda.

## Plataformas e Versões

Antes do projeto começar, temos que definir em quais plataformas o app será desenvolvido. Após essa definição, é necessário deixar claro - **inclusive em contrato** - a partir de qual versão o app terá suporte.

É válido salientar que isso depende de um estudo de público, como é feito geralmente com sites vs navegadores. Mais infos na sessão [Market Share](https://github.com/dindigital/style-patterns/wiki/Aplicativos/_edit#market-share).

Óbviamente o time de desenvolvimento **precisa** ajudar o cliente a tomar essa decisão e também informá-lo dessa questão e o que podemos fazer/indicar por ele.

É obrigação do time se atender às novidades de desenvolvimento de aplicativos.

## Versão de Suporte de Aplicativo por Release

A ideia desse ponto é ajudar a definir a partir de qual versão dos sistemas operacionais dos
dispositivos móveis daremos suporte por release de um aplicativo. Ou seja, como não podemos
garantir suporte para todas as versões do Android e iOS de um app, devemos definir uma versão
mínima.

Existem duas maneiras de definir suporte para um aplicativo: para ele como um todo ou por
releases, e geralmente trabalhamos com as duas.

A primeira garantimos que o app funcionará em todas as versões de um sistema operacional a
partir de uma mínima. Ex.: o app X funcionará em todas as versões do Android a partir da 4.4
KitKat e em todas as versões do iOS a partir do iOS 10.

A segunda o suporte é definido por release. Ex.: na primeira release do app X, daremos suporte a
partir da versão 5/5.1 Lollipop do Android e 9.3 do iOS. Na segunda release, daremos suporte a
partir da versão 6 Marshmellow do Android e 10 do iOS. Ou seja, no exemplo a cada release
aumentamos uma versão mínima do sistema operacional. Isso é utilizado pela Apple. Eles dão suporte à 3 versões atrás a partir da atual, ~~na teoria~~.

### Market Share
Para nos ajudar a definir o suporte, são necessários dois tipos de estudo: o market share dos
sistemas, global e nacional; e os sistemas dos usuários do mercado do cliente.

#### Android

O Market Share global do Android nós podemos verificar [aqui](https://developer.android.com/about/dashboards/index.html#Platform).

#### iOS

O Market Share global do iOS nós podemos verificar nos seguintes links:

- https://david-smith.org/iosversionstats/
- https://developer.apple.com/support/app-store/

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

Precisamos do [ícone](http://code.ionicframework.com/resources/icon.psd) e do [splashscreen](http://code.ionicframework.com/resources/splash.psd) [de acordo com a doc oficial do Ionic](https://ionicframework.com/docs/cli/cordova/resources/) nos tamanhos:

- Ícone: 1024x1024
- Splash: 2732x2732

Obs: De preferência os arquivos `.pds` ou `.sketch` vetorizados.

### I18n

É necessário verificar antes do desenvolvimento se o app terá suporte à internacionalização. Se possuir, podemos desenvolvê-lo já com suporte a partir da 1º versão.

## Notificações

Ao implementar notificações, precisamos responder as seguintes perguntas:

- O que o app vai fazer quando receber uma notificação?
- O que o app vai fazer quando receber uma notificação quando estiver fechado?
- E quando estiver aberto?

E também precisamos ter certeza de que as respostas dadas anteriormente funcionarão **quando o aplicativo estiver fechado**.

## Publicando o App

Infos antes e depois de realizar o upload do app na loja.

### Antes de Publicar um App

- [ ] Verificar se os _capabilities_ do app no xcode estão selecionados, ex: Push Notifications
- [ ] Verificar versão do aplicativo
- [ ] Verificar palavras chave
- [ ] Verificar demais informações do arquivo de configuração
- [ ] Verificar se **todas** as informações necessárias para executar o aplicativo em desenvolvimento estão no `readme.md`
- [ ] Adicionar testers em alfa e beta
- [ ] **TESTAR O APP EM BETA** antes de publicar em produção
- [ ] Definir padrão de mensagens de atualizações
- [ ] Checar `TODOs` do projeto

**OBS: PARA UPLOAD IOS, UTILIZE SEMPRE O ARQUIVO `.xcworkspace`**

### Após Publicar um App

- [ ] Verificar na loja se o aplicativo possui todas as informações obrigatórias preenchidas
