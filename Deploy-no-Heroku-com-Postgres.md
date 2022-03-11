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
