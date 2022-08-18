No site do heroku criar a aplicação com banco postgres, e ir em criar váriaveis de ambiente

postgres://rurfsdkaravgkd:0c2150abae171c91fc68d48c99f075aa97143fd0c1a063f200e357a16744adc9@ec2-44-192-245-97.compute-1.amazonaws.com:5432/d7j2cj0s080a0
Essa é estrutura da url.
Ir no pg admin, create server.

postgres://
User -> rurfsdkaravgkd
:
Password -> 0c2150abae171c91fc68d48c99f075aa97143fd0c1a063f200e357a16744adc9
@
Host -> ec2-44-192-245-97.compute-1.amazonaws.com
:
Port -> 5432
/
Maintenance Database -> d7j2cj0s080a0

Depois ir em advanced -> Db restriction repetir o Maintenance Database -> d7j2cj0s080a0



-----------------------------------
Quando for dar o push no heroku, precisou usar o git subtree push --prefix backend heroku main, porque estava na subpasta
ISSO AQUI FOI NO DS MOVIE






----------------------------------------------

Para fazer o  procedimento por linha de comando

https://www.udemy.com/course/spring-boot-ionic/learn/lecture/8256792#questions/13309324










Postgres no Heroku
2 votos a favor
Danillo Tomaz · Aula 59 · 1 ano atrás
-> Definindo o path do postgres na variaveis de ambiente do windows.



1º aperte a tecla do "windows + pause"

2º clique em  configurações avançadas do sistema

3º clique no botão "variáveis de ambiente..."

4º em variáveis do sistema selecione a variavel "Path" e insira o diretório do postgres.

O padrão do diretório do postgres é este, onde o VERSION é a versão usada no postgres.

C:\Program Files\PostgreSQL\<VERSION>\bin

Após todos estes passos conseguirá fazer o backup do postgres.


-> Backup no Postgres

Execute o seguinte comando.

> pg_dump -U postgres -O -d cursomc > db.sql

Onde está postgres troque para o usuário do banco de dados, onde está cursomc troque para o nome do BD e em db.sql é o nome do arquivo a ser gerado, será salvo na pasta que for aberto o cmd, ou caso queira pode colocar o diretório completo exemplo c:\sql\db.sql, o nome -O fará que não tenha nenhum "owner" caso não coloque ele irá inserior os dados com o owner postgres e não irá funcionar para adicionar no add-on Heroku Postgres


-> Adicionando o add-on Heroku Postgres e verificando os dados.

Adicione o add-on Heroku Postgres, na tela principal do projeto que foi criada no heroku  clique no nome do heroku postgres onde irá abrir uma nova aba, nesta nova aba acesse a aba "settings" e clique no botão "View Credentials…" neste local irá aparecer dados por exemplo:






Host ec2-34-214-183-130.compute-1.amazonaws.com

Database d982r2roxxx

User pimdmnfctxxxx

Port 5432

Password 70484aa9cf13EsvXypz9PHeegkyEaL9nhnziUgTACZxxxx

URI postgres://pimdmnfctxxxx:70484aa9cf13cNBeyxxBVDuXCoHWaA8mMmfKyPMXBvxxxx@ec2-34-214-183-130.compute-1.amazonaws.com:5432/d982r2roxxx

Heroku CLI heroku pg:psql postgresql-trapezoidal-1234 --app spring-ionic



-> Importando o banco de dados.



OBS: Ao importar o banco de dados pelo cmd infelizmente ocorre um erro que pode ser contornado abrindo o arquivo que foi criado, copiar todo conteúdo e criar um novo arquivo e colar o conteúdo, porém caso conecte no pgAdmin com os dados acima pode ser usado o arquivo sem fazer esta cópia.



Criei um novo arquivo copiei e coloquei e defini o nome do arquivo de db.backup

Faça o login e depois execute o comando abaixo mudando o nome-do-app

> heroku login

> heroku pg:psql --app nome-do-app -f db.backup

Na página do Heroku Postgres dará para ver na aba Overview quantos ROWS contém.





PS: caso apareça este erro abaixo é porque não copiou os arquivos como foi informado:

psql:db.sql:1: ERROR:  syntax error at or near "ÿ_"

LINE 1: ÿ_-



PS²: Na próxima aula vai precisar da URI que fica na janela do credentials do Heroku Postgres.




