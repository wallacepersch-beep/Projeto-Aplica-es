# Salto Ventoso - sistema de reservas de mesa

Trabalho da faculdade de aplicações web. É um site de restaurante onde o cliente consegue reservar uma mesa e o administrador consegue ver e mexer em todas as reservas. O cardápio só aparece no site, os pratos não são reservados, só as mesas.

Integrantes: João vitor e Wallace

O projeto tem duas partes que conversam entre si:

- a API em PHP (pasta api), que mexe no banco de dados MySQL
- o site em HTML, CSS e JavaScript (pasta frontend), que chama a API usando fetch

O site não acessa o banco direto. Tudo passa pela API, que devolve JSON.

## Como rodar

Nós criamos rodando através do WampServer

1. Colocar a pasta do projeto dentro de C:\wamp64\www
2. Ligar o Wamp (Apache e MySQL precisam estar verdes)
3. No phpMyAdmin, importar o arquivo banco.sql. Cuidado: ele começa com DROP DATABASE, então se importar de novo apaga o banco e cria tudo do zero
4. Se o MySQL tiver senha, mudar em api/conexao.php (por padrão é root sem senha)
5. Abrir no navegador http://localhost/Projeto-Aplica-es/api/mesas.php. Se aparecer as mesas em JSON, a API está funcionando
6. O site fica em http://localhost/Projeto-Aplica-es/frontend/index.html

## Como as pastas estão organizadas

    api/
        conexao.php       conexão com o banco (PDO)
        funcoes.php       funções que os outros arquivos usam
        auth.php          login, devolve o token
        reservas.php      criar, listar, editar e cancelar reservas
        mesas.php         lista as mesas
        dao/              uma classe para cada tabela, só com o SQL
    frontend/
        index.html, cardapio.html, sobre.html    páginas só de visualização
        reserva.html          formulário para reservar
        consultar.html        o cliente entra com CPF e telefone e vê as reservas dele
        login-admin.html      login do administrador
        admin.html            lista de todas as reservas
        visual-novo.css       o visual do site
        js/                   os scripts de cada página
    banco.sql             cria o banco, as tabelas e alguns dados de exemplo
    testes-api.sh         testes com curl

## Banco de dados

O banco se chama restaurante e tem 5 tabelas:

- clientes: nome, telefone e cpf (o cpf não pode repetir)
- mesas: só o id e quantos lugares a mesa tem
- reservas: o cliente, a mesa (pode ficar vazia), a data e quando foi criada. Tem chave estrangeira para clientes e para mesas
- usuarios_admin: usuário e a senha guardada como hash
- tokens_api: os tokens de login, explicado mais abaixo

Uma reserva é de um cliente, e um cliente pode ter várias reservas (relação 1 para N).

## A API

### conexao.php
Cria a conexão com o MySQL usando PDO. Se não conseguir conectar, responde erro 500 em JSON. Também tem a constante DEBUG: quando está true o erro 500 mostra o detalhe do que deu errado, e depois que o projeto estiver pronto é para mudar para false. Tem também a constante TOKEN_FIXO, explicada na parte de token.

### funcoes.php
Funções que são usadas pelos três arquivos da API:

- cabecalhos(): coloca o Content-Type de JSON e o CORS (para o site conseguir chamar a API). Quando o navegador manda um OPTIONS antes da requisição, responde 204 e para
- responder(): define o status, escreve o JSON e encerra o script
- erro(): atalho do responder para mandar {"message": "..."}
- erroDoServidor(): responde 500 quando o PHP ou o banco dá erro
- lerBody(): lê o JSON que veio no corpo da requisição e transforma em array
- texto(): tira os espaços das pontas
- exigirToken(): confere o header Authorization e devolve os dados de quem está logado (explicado mais abaixo)

### dao/
DAO é uma classe por tabela que só faz o SQL. Todas usam prepare e execute com ? (nunca juntando variável no texto do SQL) para evitar SQL injection. Cada uma tem funções como inserir, listar, buscarPorId, atualizar e excluir.

- ClienteDAO: também tem buscarPorCpf e buscarPorCpfTelefone, que o login usa
- MesaDAO
- ReservaDAO: tem o listarPorCliente, para o cliente ver só as dele
- UsuarioDAO: busca o admin pelo nome de usuário
- TokenDAO: criar o token e procurar um token (explicado abaixo)

### mesas.php
Só aceita GET e lista as mesas. É público, não precisa de token. Qualquer outro método dá 405.

### auth.php
Só aceita POST. Recebe um campo tipo:

- cliente: manda cpf e telefone. Se bater com um cliente do banco, devolve um token que vale 2 horas
- admin: manda usuario e senha. A senha é conferida com password_verify contra o hash do banco. Se estiver certo, devolve um token que vale 4 horas

Se faltar campo dá 400, se os dados não baterem dá 401.

### reservas.php
Usa um switch no método HTTP:

- GET: sem id lista as reservas, com ?id= mostra uma só. Precisa de token. O admin vê todas e o cliente só as dele
- POST: cria uma reserva. É público, porque quem nunca reservou ainda não tem login. Se o CPF ainda não existe, cria o cliente junto
- PUT ?id=: edita nome, telefone, data e mesa. Precisa de token
- DELETE ?id=: cancela a reserva. Precisa de token

A validação é feita no servidor: nome, telefone com DDD (10 ou 11 números), CPF com 11 números, data no formato AAAA-MM-DD que exista no calendário e que não seja no passado, e a mesa tem que existir (ela é opcional). Se algo estiver errado responde 400.

### Códigos de resposta que a API usa

- 200 deu certo
- 201 criou (o POST de reserva)
- 400 dado inválido ou faltando
- 401 sem token, token errado ou vencido, ou login errado
- 403 tem token, mas não pode mexer nessa reserva (cliente tentando ver a de outra pessoa)
- 404 não achou a reserva
- 405 método HTTP não permitido nesse arquivo
- 500 erro no PHP ou no banco

## Como funciona o token

Depois do login o cliente ou o admin recebe um token, que é como um crachá. Nas próximas requisições ele manda o token no header:

    Authorization: Bearer <token>

Passo a passo:

1. No login, o PHP gera o token com bin2hex(random_bytes(32)), que dá 64 caracteres aleatórios. Cada login gera um token diferente
2. No banco não guardamos o token, guardamos só o hash dele (SHA-256) na tabela tokens_api, junto com o tipo (cliente ou admin), de quem é e quando vence. Assim, se alguém copiar o banco, não consegue usar os tokens
3. Quando chega uma requisição numa rota protegida, o exigirToken() lê o header, calcula o hash do token recebido e procura na tabela, só aceitando se ainda não venceu
4. Se não achar, responde 401. Se achar, devolve quem é e o tipo, e o reservas.php usa isso para decidir o que a pessoa pode ver (por isso o 403)

A senha do admin usa bcrypt (password_hash e password_verify) e não SHA-256, porque senha de gente é fácil de adivinhar e o bcrypt é de propósito lento.

A vantagem de ter um token por usuário, em vez de um token fixo igual para todo mundo, é que a API sabe quem é a pessoa. Com um token fixo só dá para saber que quem mandou conhece o segredo, e não dá para fazer o cliente só ver as reservas dele.

### O TOKEN_FIXO

Para conseguir testar tudo no Postman sem precisar fazer login toda hora, existe um token fixo definido em api/conexao.php. Se o token enviado for igual a ele, o exigirToken() libera como se fosse o admin, sem consultar o banco. É só para teste. Num projeto de verdade seria removido ou ficaria fora do código.

## O site (frontend)

- api.js: é carregado nas páginas que usam a API. Tem a função requisitar(), que faz o fetch para a API, e também funções que montam a URL, mostram mensagem na tela, escapam HTML e formatam data
- reserva.html e reserva.js: o formulário de reserva. Carrega as mesas do mesas.php para o select e envia o POST. Mostra o número da reserva criada
- consultar.html e consultar.js: o cliente entra com CPF e telefone, o site chama o auth.php e guarda o token no sessionStorage, e depois lista as reservas dele
- login-admin.html e login-admin.js: faz o login do admin e guarda o token no sessionStorage
- admin.html: a lista com todas as reservas
- gerenciar-reservas.js: usado tanto pela página do cliente quanto pela do admin. Lista as reservas numa tabela e tem os botões de editar e cancelar. Se a API responder 401, apaga o token e pede login de novo

O token fica no sessionStorage, então ao fechar a aba o login se perde.

## Como testar

Pelo Postman (extensão do VS Code): criar uma coleção com as variáveis base_url (o endereço da pasta api) e token, e usar Authorization do tipo Bearer Token com {{token}}. As requisições principais são listar mesas, criar, listar, buscar, editar e apagar reserva. Também dá para testar os erros: sem token (401), token errado (401), body vazio (400), id que não existe (404), PATCH (405), e o login de cliente seguido de um GET na reserva de outra pessoa (403).

Pelo terminal (Git Bash), dentro da pasta do projeto:

    bash testes-api.sh

Se a pasta do projeto tiver outro nome, passar o endereço da API:

    API_URL="http://localhost/OUTRA_PASTA/api" bash testes-api.sh

O script testa os sucessos e os erros e mostra OK ou FALHOU em cada um. Ele cria reservas e clientes de teste, então não é para rodar em um banco que alguém use de verdade.

## Login para teste

O administrador de exemplo é o usuário admin. A senha de teste está definida no banco.sql como hash, e é só para desenvolvimento. Para clientes, os dados de exemplo estão no final do banco.sql (por exemplo, Ana Souza, CPF 11144477735 e telefone 51991111111).

## Coisas que ainda não fazem(Para melhorar)

- Não existe regra de conflito de mesa: duas reservas podem usar a mesma mesa no mesmo dia
- O login do cliente (CPF + telefone) é simples, não tem limite de tentativas e o CPF só tem o tamanho conferido
- Trocar o telefone numa reserva troca o telefone do cliente, que também faz parte do login dele
- Os tokens vencidos continuam na tabela tokens_api
- O DEBUG está ligado e o CORS está liberado para qualquer site (Access-Control-Allow-Origin: *). Para publicar de verdade seria preciso mudar isso
