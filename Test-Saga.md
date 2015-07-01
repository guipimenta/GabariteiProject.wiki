# Introdução à testes Angular

##1. Introdução

Entre as diversas vantagens do Angular, temos o ponto principal que se refere a ambundância de ferramentas de testes disponíveis para o framework. 

Dessa forma, além de manter organizado o código (forçando o Design Pattern MVC no código javascript), temos a possibilidade de atingir um elevado coverage de testes javascript (podendo chegar a 100% em muitos casos).

Um pequeno vídeo do Google Tech Talk, dos criadores do Karma: [Karma Tech Talk](https://www.youtube.com/watch?v=YG5DEzaQBIc)

Para tanto, nós, a equipe de desenvolvimento, preparamos a configuração de algumas ferramentas importantes para os testes no lado javascript:

###a) Karma 

É um test runner, permitindo configurar pré-processadores dos arquivos a serem testados. Por exemplo, se nosso código está escrito em Coffee Script, podemos configurar um preprocessor para compilar os arquivos em javascript antes de executar os testes. Podemos transformar templates html em javascript. 

Além disso, é possível integrar reporters, possibilitando gerar relatórios personalizados de coverage.

*Web*: [Karma](http://karma-runner.github.io/0.12/index.html)

###b) Jasmine

Framework para desenvolvimento de testes orientados a comportamento. É uma ferramenta que possibilita escrever testes de maneira simples, organizada. Note que é uma ferramenta javascript e não angular. Logo, pode ser utilizada para qualquer tipo de desenvolvimento javascript (como, por exemplo, aplicativos Node)

*Web*: [Jasmine](http://jasmine.github.io/2.3/introduction.html)

##2. Getting to work

Você já deve ter instalado o Node JS para rodar a aplicação: o projeto necessita do Bower para rodar o Angular, o Bower é uma aplicação NodeJS, logo, o ambiente Node deve estar instalado).

Logo após isso, você provavelmente vai querer personalizar (ou, pelo menos, conhecer) o arquivo de configuração do Karma:

```javascript
module.exports = function(config){
  config.set({

    basePath : '../',

   // Plugins para aumentar as opções do Karma
    plugins : [
            'karma-chrome-launcher',
            'karma-firefox-launcher',
            'karma-phantomjs-launcher',
            'karma-jasmine',
            'karma-nested-reporter',
            'karma-coverage',
            'karma-htmlfile-reporter',
            'karma-spec-reporter'
            ],
      reporters: ['nested', 'coverage', 'spec'],
      
    coverageReporter: {
      type: 'text-summary',
      dir: 'coverage/'
    },

    // Avisa o Karma que queremos preprocessar os arquivos com o coverage
    // Futuramente vamos usar algum conversor de coffeescript
    preprocessors: {
      'app/assets/javascripts/gabaritei-*': ['coverage']
    },

    files : [
      'vendor/assets/bower_components/angular/angular.js',
      'vendor/assets/bower_components/angular-route/angular-route.js',
      'vendor/assets/bower_components/angular-resource/angular-resource.js',
      'vendor/assets/bower_components/angular-mocks/angular-mocks.js',
      'app/assets/javascripts/gabaritei-*',
      'test-angular/unit/**/*.js'
    ],


    autoWatch : false,
    singleRun : true, // Podemos desabilitar para visualizar os testes sendo rodados no browser (ele cria um servidor e fica esperando que um browser se conecte). É melhor para debugar os testes, mas ruim se só quisermos rodar os testes. Por isso, habilitado por default.

    frameworks: ['jasmine'], // Define que usaremos o Jasimine

    browsers : ['PhantomJS'], // Define que a engine para rodar os Javascripts é o PhantomJS

    junitReporter : {
      outputFile: 'test_out/unit.xml',
      suite: 'unit'
    }

  });
};
```

