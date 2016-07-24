Assim que você executar a aplicação em seu navegador, será apresentado uma página de boas vindas indicando que o processo ocorreu bem e o Ofir está funcionando. 

![Mensagem de boas vindas](http://i68.tinypic.com/29okin7.png)

Por padrão a url apresentada no navegador será: 
> localhost/Ofir_Framework-0.1/?home=index <br>
> (home) é o nome do Controller e (index) é o nome do Método desse Controller <br>

O Ofir apresenta esse Controller e esse método pelo fato dele está declarado em um arquivo chamado <br>
> start_application.php <br>

 O arquivo está localizado na raiz principal do projeto.
Se você abrir essa página em um editor de texto qualquer, verá a seguinte linha de código php:

```PHP
<?php 
# Set the name of the first controller of the application 
# and the first method of the application
$start_application_by = 'home.index';
```
É nessa página que você ira dizer ao Ofir qual Controller e qual método será chamado assim que a sua aplicação for acessada. Imagine isso como o index da sua aplicação. Repare que o valor passado para essa variável é justamente o mesmo apresentado na barra do navegador. 
