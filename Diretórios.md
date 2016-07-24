Os diretórios do Ofir são:

1. controllers
1. database
1. layouts
1. library
1. models
1. public
1. service
1. system
1. views

Nós recomendamos que seja tomado bastante cuidado com a pasta (system) pois dentro dela encontra-se o core do Ofir e qualquer mudança nos arquivos contidos nela, implicará em um mal funcionamento do Framework. 

Os nomes dos diretórios são bem auto-explicativos.

# controllers:
Dentro deste diretório deve ser colocado todos os Controllers da sua aplicação.
# database: 
Dentro desse diretório, existe um arquivo chamado "database_config.php". Neste arquivo serão declaradas as suas configurações de banco de dados, como: Domínio, Nome do Banco de Dados, Nome de usuário e a senha de acesso.
Você também possui a opção de declarar as configurações do seu servidor de teste, localhost, como o seu servidor de produção.
# layouts: 
Nesse diretório você pode colocar todos os layouts que a sua aplicação usará! Um grande exemplo disso é no fato de que um sistema pode ter uma área administrativa e uma área publica. Geralmente a área administrativa é bem diferente da área publica. O Ofir te possibilita ter vários layouts e todos devem ser colocados dentro desse diretório. 
# library: 
Dentro desse diretório você pode colocar bibliotecas de terceiros que contenham varias pastas para funcionar. O local correto para isso é justamente o diretório library. 
# Models:
Nesse diretório ficaram todos os modelos da sua aplicação.
# public:
Esse diretório deve conter todos os seus arquivos front-ends, como: js, css, imgs... Todos organizados por tipos de arquivos, como uma pasta para os arquivos css, outra para os arquivos js e img...
# service:
Dentro deste diretório deve conter classes que te ajudarão em algum serviço, como: O enviou de um email, upload de imagens... Classes que não precisem de diretórios para funcionar, ou seja, as mesma devem está na raiz do diretório service.
# system:
Esse diretório é muito importante, pois dentro dele encontra-se o core do Ofir. Em outras palavras, são arquivos indispensáveis para o funcionamento do Framework.
# views:
Dentro deste diretório, devem conter subdiretórios para separar de forma organizada todas as suas views. Um sistema pode conter centenas de views e organizar um grupo delas dentro dos seus respectivos diretórios é uma forma que facilita bastante o entendimento. 