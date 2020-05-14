## Nodemon & Sucrase
* O Sucrase permite que agt possa usar 'imports' nos módulos da aplicação e 'export default'. Instalação do sucrase ```yarn add sucrase -D```.

* Lembrando que o Nodemon é usado por causa do auto-reloading, para usá-lo junto com o Sucrase precisamos configurar nosso package.json. A ideia é que ele execute Nodemon, mas antes executar o Sucrase para que os 'imports' sejam bem interpretados. Vamos configurar um "scripts" dentro do package.json: 

```
  "scripts": {
    "dev": "nodemon src/server.js"
  },
```

* Depois criar um novo arquivo chamado ```nodemon.json```, aqui o sucrase é executado. 

```
{
  "execMap": {
    "js": "node -r sucrase/register"
  }
}
```

* Para executar: yarn dev

## Sequelize & MVC:
* O Sequelize é uma ORM, ou seja, é uma abstração do banco de dados usando a arquitetura MVC. Na arquitetura MVC, para as tabelas users e projects, os models seriam os arquivos ```users.js``` e ```projects.js```. O Sequelize permite que você use JS em vez de SQL.

* Para criar um usuário, seria assim:
```
User.create({
  name: 'Ian Luccas',
  email: 'ianlucas2503@gmail.com'
})
```

* Para buscar UM usuário:
```
User.findOne({
  "where": {
      name: 'Ian Luccas'
  }
})
```

* Outra coisa que temos que ter é as ```MIGRAÇÕES```, é necessário para que nossa base de dados fique conscistente. As migrações mantém a base de dados atualizadas entre todos os desenvolvedores do time e também no ambiente de produção. Uma migration já criada e repassada NÃO pode ser editada, ou seja, crie uma nova migration para realizar as alterações que vc precisa.

* É possível desfazer uma migração se errarmos em algo enquanto tivermos desenvolvendo a feature, isso é possível graçar a operação de ROLLBACK ou DOWN como está explícito lá no arquivo migration.

* Será utilizado a arquitetura MVC. O controller na verdade é uma classe que retorna um JSON sendo que um controller não pode chamar outro controller ou ele mesmo. Cada model tem o seu controller.

* Um novo controller pode ter no máximo 5 métodos:

```index()```: listagem

```show()```: exibir um único item

```store()```: cadastrar

```update()```: alterar

```delete()```: deletar

## Padronização do Código
* ESLint, Prettier & EditorConfig

## Configuração do Sequelize
* Estrutura de Pastas:
```
├───app
│   ├───controllers
│   └───models
├───config
|----------database.js
└───database
    └───migrations
```

* Ìnstalar o ```yarn add sequelize``` e também ```yarn add sequelize-cli -D```. O CLI vai facilitar na criação de migrations e outros comandos no terminal. 

* Criar um arquivo no diretório principal: ```.sequelizerc``` e mudá-lo para a linguagem de JS. Esse arquivo vai ser responsável por exportar todos os arquivos de configuração que criamos acima.

```
const {resolve} = require('path');

module.exports = {
  config: resolve(__dirname, 'src', 'config', 'database.js'),
  'models-path': resolve(__dirname, 'src', 'app', 'models'),
  'migrations-path': resolve(__dirname, 'src', 'database', 'migrations'),
  'seeders-path': resolve(__dirname, 'src', 'database', 'seeds')
}
```

* No arquivo ```database.js```, temos:

```
module.exports = {
  dialect: 'postgres',
  host: 'localhost',
  username: 'postgres',
  password: 'postgre',
  database: 'gobarber',
  define: {
    timestamps: true,
    underscored: true,
    underscoredAll: true
  },
};
```
No caso do 'postgres', nós temos que instalar a depedência ``` yarn add pg pg-hstore```. Sendo o 'timestamps' responsável por criar em cada registro uma informação para a data da adição e a data da última modificação. O 'underscored' é usado para definir o nome das tabelas e colunas, seguindo o padrão: 'data_de_nascimento', com caixa baixa e usando underline.

## Criando as migrations
Podemos usar o cli do sequelize em que instalamos pra nos ajudar a criar nossas migrations.

* Criando uma migration: yarn sequelize migration:create --name=create-users

* Adicionando a migration: yarn sequelize db:migrate

* Removendo uma migration: yarn sequelize db:migrate:undo

* Removendo todas as migrations: yarn sequelize db:migrate:undo:all

```
'use strict';

module.exports = {
  up: (queryInterface, Sequelize) => {
    return queryInterface.createTable('users',
      {
        id: {
          type: Sequelize.INTEGER,
          allowNull: false,
          autoIncrement: true,
          primaryKey: true
        },
        name: {
          type: Sequelize.STRING,
          allowNull: false,
        },
        email: {
          type: Sequelize.STRING,
          allowNull: false,
          unique: true
        },
        password_hash: {
          type: Sequelize.STRING,
          allowNull: false,
        },
        provider:{
          type: Sequelize.BOOLEAN,
          allowNull: false,
          defaultValue: false
        },
        created_at:{
          type: Sequelize.DATE,
          allowNull: false
        },
        updated_at:{
          type: Sequelize.DATE,
          allowNull: false
        }
      }
    );
  },

  down: (queryInterface) => {
    return queryInterface.dropTable('users');

  }
};

```

* Depois disso, crie o Model User. Vale lembrar que ainda não temos uma conexão com o BD. Para criar o Model User, temos que receber por parâmetro um 'sequelize', ou seja, uma conexão. Essa conexão será criada em ```index.js``` dentro da pasta migrations. Depois disso, esse arquivo com as conexões precisa ser chamado em algum lugar, isso acontece no arquivo ```app.js```

* Para usar os Models nas rotas é o seguinte: vc importa o Model e depois vc define a função da rota como assíncrona (async), com isso é possível usar o 'await'. 

## Feature
* Para uma funcionalidade (Cadastro de Usuário, por ex) podemos criar um controller para administrá-la.

```
import User from '../models/User';

class UserController {
  async store(req, res){
    const email_exist = await User.findOne({where:{ email: req.body.email}});

    if(email_exist){
      return res.status(400).json({
        ERROR: "e-mail already exists"
      });
    }

    const {id, name, email, provider} = await User.create(req.body);

    return res.json({
      id: id,
      name: name,
      email: email,
      provider: provider
    });
  }
}

export default new UserController();
```

* Após isso, é só chamar o controller nas rotas:

```
import Router from 'express';
import UserController from './app/controllers/UserController';

const routes = new Router();


routes.post('/users', UserController.store);

export default routes;
```

## Hash de senhas

O que vai acontecer é que o usuário vai enviar a sua senha na requisição (sem criptografia). Dependência: ```yarn add bcryptjs```. Vale lembrar que os campos dentro do MODEL não reflete exatamente os campos que nós temos no Banco de Dados. Com isso, vamos criar um novo campo no MODEL USER chamado 'password'. Eu recebo essa password e utilizo uma criptografia para gerar uma password_hash.

```
password: Sequelize.VIRTUAL
```

Para fazer a criptografia antes de salvar os dados, vamos usar um 'Hook' do próprio Sequelize. Esses Hooks permitem agt adicionar trechos de códigos baseados em alguma ação. 

```
    /*todos os usuários antes de serem salvos, irão passar por aqui*/
    this.addHook('beforeSave', async (user) =>{
      
      if(user.password){
        user.password_hash = await bcrypt.hash(user.password, 8);
      }
    })
```

## JWT

Json Web Token. 

![JWT](https://user-images.githubusercontent.com/53804505/81928368-8621b380-95bb-11ea-8b5d-d9d387666428.PNG)

Dependência: ```yarn add jsonwebtoken```. Eu importo o jwt dentro do 'SessionsController.js', é aqui que vamos controlar a parte de sessão do usuário. Vc pode criar um arquivo 'authConfig' para definir as configurações JWT do seu token.

```
import jwt from 'jsonwebtoken';

import User from '../models/User';
import authConfig from '../../config/authConfig';

class SessionsController{
  async store(req, res){

    const {email, password} = req.body;

    const user = await User.findOne({where: {email}});

    if(!user){
      // Erro 401 quer dizer erro de permissão
      return res.status(401).json({ERROR: "User not found"});
    }

    if(!(await user.checkHash(password))){
      return res.status(401).json({ERROR: "Password does not match"});
    }

    
    const {id, name } = user;

    return res.status(200).json({
      user: {
        id,
        name,
        email
      },
      token: jwt.sign( {id} , authConfig.string_gobarber, {
        expiresIn: authConfig.expiresIn 
      })
    });

    // -  O primeiro parâmetro do método sign é o payload
    // - O segundo parâmetro é uma string único só para sua aplicação. O site do 
    // md5online pode ser usado.
    // - O terceiro parâmetro é para as configurações do token, dizer por ex 
    // quanto tempo esse token é válido

  }
}

export default new SessionsController();
```

## Middleware de Autenticação

É possível adicionar um Middleware global dentro das rotas no arquivo routes.js. Esse middleware só irá permitir o acesso a determinadas rotas se o usuário possuir um token de autenticação válido. Com isso, o usuário precisa enviar o seu token em TODAS as suas requisições. O token pode ser enviado dentro da parte de "Authorization" do Postman ou então na parte do próprio cabeçalho.

```
routes.post('/users', UserController.store);
routes.post('/sessions', SessionsController.store);

// - Agora eu vou adicionar um Middleware Global. Ele será válido para todas as 
// rotas ABAIXO dele

routes.use(Auth);
routes.put('/users', UserController.update);
```

## Validando dados de Entrada

Como se fosse o 'form' lá do Django. Para validação, tem uma biblioteca de schema valition chamada: ```yarn add yup```