## Desafio 02

* [Desafio 02: Rocketseat](https://github.com/Rocketseat/bootcamp-gostack-desafio-02)
* [Desafio concluído](https://github.com/ianAraujj/FastFeet-BackEnd)

## Lembrete:

Todo Model precisa ser declarado dentro do ARRAY que fica no arquivo `index.js`. É lá onde a conexão com o banco de dados é feita.

## Upload de arquivos

Na hora de um cadastro por exemplo, além das informações, o usuário também pode ter uma foto. A forma de implementar isso foi através de requisições separadas. Em uma requisição são enviadas as informações de cadastro no formato json. Após isso, a foto é enviada em outra requisição. Essa segunda requisição vai ter um formato diferente, não é um corpo de json. Dependência `yarn add multer`. O multer consegue lidar com o formato da requisição contendo arquivos como foto.

Organização: crie uma pasta específica para receber as imagens. Também vamos criar um arquivo dentro da pasta 'config' para definir as configurações do multer. Por último, precisamos definir uma rota para receber essas imagens.

```
import multer from 'multer';
import crypto from 'crypto';
import {extname, resolve} from 'path';

// extname serve para verificar qual a extensão do arquivo

export default {
  storage: multer.diskStorage({
    destination: resolve(__dirname, '..', '..', 'temp', 'uploads'),
    filename: (req, file, cb) => {
      crypto.randomBytes(16, (err, res) =>{
        if(err){
          return cb(err);
        }

        return cb(null, res.toString('hex') + extname(file.originalname));
      });
    }
  })
};
```

Depois, vc pode colocar toda a lógica das rotas dentro do 'FileController'. Após isso, precisamos criar uma tabela no banco de dados para guardar as referências para as imagens. Fluxo: Criar a migração -> executar a migração -> criar o Model -> Adicionar o Model no index. Com isso, as referências para o avatar vão estar sendo salvas no Banco de Dados, no entanto, ainda falta o relacionamento entre a tabela 'users' e a tabela 'files'. Lembrando que não podemos modificar uma migration, as migratiosn são como linhas do tempo. A melhor maneira de fazer isso é criar outra migration. A nova migration vai ser um pouco diferente, ela vai apenas adicionar um novo campo para a tabela 'users'.

```
'use strict';

module.exports = {
  up: (queryInterface, Sequelize) => {
    return queryInterface.addColumn(
      'users', 
      'id_avatar',
      {
        type: Sequelize.INTEGER,
        references: {model: 'files', key:'id'},
        onUpdate: 'CASCADE',
        onDelete: 'SET NULL',
        allowNull: true
      }
    )
  },

  down: queryInterface => {
    return queryInterface.removeColumn('users', 'id_avatar');
  }
};

```

Agora, para atualizar o usuário, no corpo da requisição, precisamos mandar o 'id_avatar'. No entanto, o model user não tem essa campo. A parte mais complicada que eu achei foi essa, para definir esse relacionamento dentro do Model e também fazer um paranauê lá no index.

No Model User, fazemos isso:

```
  static associate(models){
    this.belongsTo(models.File, {
      foreignKey: 'id_avatar'
    });
  }
```

No Index, fica: 

```
    models
      .map(model => model.init(this.connection))
      .map(model => model.associate && model.associate(this.connection.models));
```

O interessante é que na rota eu não atualizo o usuário se o id_avatar informado não tiver na base de dados, isso é feito automaticamente. Se o id_avatar da requisição for '20', mas não há nenhum Model File cujo id é 20, então a atualização do usuário não ocorre.

## Um pouco mais sobre os Models

```
    const providers = await User.findAll({
      where: {
        provider: true
      },
      attributes: ['id', 'name', 'email', 'id_avatar'],
      include: [{
        model: File,
        attributes: ['name', 'path'],
      }]
    });
```

Depois você pode ver como faz para renomear os atributos.

## Servindo arquivos estáticos

No model fica:

```
  static init(sequelize) {
    super.init(
      {
        name: Sequelize.STRING,
        path: Sequelize.STRING,
        url: {
          type: Sequelize.VIRTUAL,
          get() {
            return `http://localhost:3333/files/${this.path}`;
          }
        }
      },
      {
        sequelize,
      }
    )


    return this;
  }
```

Mas antes, precisamos dizer para o express em que rota vamos fornecer esses arquivos estáticos. Em app.js, devemos colocar:

```
  middlewares(){
    this.server.use(express.json());

    this.server.use('/files', express.static(path.resolve(__dirname, '..', 'temp', 'uploads')))
  }
```

## Mais sobre migration

Quando vc tem mais de um relacionamento para a mesma tabela dentro do Model, vc tem que usar o 'as', como:

```
  static associate(models){
    
    this.belongsTo(models.User, {
      foreignKey: 'id_user',
      as: 'user'
    });

    this.belongsTo(models.User, {
      foreignKey: 'id_provider',
      as: 'provider'
    })
  }
```

O 'SET NULL' quer dizer que se o Usuário for deletado, o campo de referenciamento fica nulo. Isso é melhor do que CASCADE, pois vc mantém um histórico.
```
    return queryInterface.createTable('agendamentos', { 
      id: {
        type: Sequelize.INTEGER,
        allowNull: false,
        autoIncrement: true,
        primaryKey: true
      },
      date: {
        type: Sequelize.DATE,
        allowNull: false,
      },
      id_user:{
        type: Sequelize.INTEGER,
        references: {model: 'users', key:'id'},
        onUpdate: 'CASCADE',
        onDelete: 'SET NULL',
      },
      id_provider:{
        type: Sequelize.INTEGER,
        references: {model: 'users', key:'id'},
        onUpdate: 'CASCADE',
        onDelete: 'SET NULL',
      },
      canceled_at: {
        type: Sequelize.DATE
      },
      created_at:{
        type: Sequelize.DATE,
        allowNull: false
      },
      updated_at:{
        type: Sequelize.DATE,
        allowNull: false
      }
    });
```