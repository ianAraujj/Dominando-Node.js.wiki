## [Desafio 02: Rocketseat](https://github.com/Rocketseat/bootcamp-gostack-desafio-02)

## [Desafio concluído](https://github.com/ianAraujj/FastFeet-BackEnd)

* Lembrando que todo Model precisa ser declarado dentro do ARRAY que fica no arquivo `index.js`. É lá onde a conexão com o banco de dados é feita.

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