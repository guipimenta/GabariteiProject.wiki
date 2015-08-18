Recentemente, tive contato com o Grunt, um task runner de JavaScript.

A princípio não sabia muito bem o que poderíamos fazer com ele, só estávamos utilizando ele para gerar a documentação do Angular. Mas pesquisando a fundo, descobri que ele pode fazer muito mais coisas por nós.

É possível substituir o Asset Pipeline inteiro do rails pelo Grunt. Por dois dias eu fiz testes com isso, mas sem muito sucesso. Isso traria algumas vantagens, mas no final achei que a complexidade adicionada ao projeto não valeria a pena.

Porém, ainda assim podemos usar o Grunt para várias coisas. Basta instalarmos no projeto as diferentes tasks que ele pode executar. As que eu instalei de exemplo:

  * jshint: identifica erros em arquivos JavaScript (ponto-e-vírgulas faltando, operadores mal utilizados, etc)
  * jsbeautifier: deixa arquivos JS, CSS e HTML mais "bonitos" (indenta e corrige espaços, basicamente)
  * todos: identifica TODOs em qualquer arquivo (sim, até nos arquivos Ruby). Podemos começar a anotar no próprio código coisas que ainda faltam para fazer e se lembrar usando essa task.
  * ng-docs: a task que já estava instalada, gera a documentação do código Angular

Para instalar tasks, basta rodar no diretório do projeto:

`npm install nome-da-task --save-dev`

A opção save-dev inclui a task no arquivo de dependências (package.json)
Assim, podemos só rodar um npm install pra instalar tudo de uma vez.

A página oficial do grunt mostra todos os plugins que existem:

http://gruntjs.com/plugins

Podemos dar uma olhada e encontrar mais ferramentas úteis!