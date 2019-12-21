Softwares utilizados: Google Planilhas e Google Data Studio

Primeiramente,deve-se ter uma noção básica destes softwares, segue o link de um canal do Youtube que ensina tais noções necessárias:

https://www.youtube.com/channel/UC8p19gUXJYTsUPEpusHgteQ

Para se entender o funcionamento do BI de Gente e Gestão deve-se primeiramente entender dois conceitos: NPS (Net Promoter Score) e Pirâmide de Maslow.
Os links abaixo explicam tais conceitos:
NPS: https://satisfacaodeclientes.com/net-promoter-score/

Pirâmide de Maslow: https://www.sbcoaching.com.br/blog/piramide-de-maslow/

Após entender tais conceitos, pode-se começar o processo de BI, este que é feito nas seguintes etapas:

1) Tratamento dos dados

Se faz necessário organizar os dados das abas correspondentes as respostas do formulário da seguinte forma:

https://drive.google.com/drive/folders/1HZ9dNvhvgjjg0dVpupZzfZWB-JYZWq_Q

Para cálculo dos campos de "CATEGORIA" foram utilizadas as seguintes formas:

Fisiológicas=     MÉDIA (3;4;5d)
Segurança=        MÉDIA (5a;5b;5c)
Relacionamento=   MÉDIA (6)
Estima=           MÉDIA (7b;7c)
Autorealização=   MÉDIA (7a)




Os valores do campo NECESSIDADE são correspondentes as seguintes necessidades (vide pirâmide de Maslow), conforme tabela abaixo:

https://drive.google.com/open?id=1K8ti1x8yLIVJFGV_6mzBhV5qRBjTggEb


2) Tabela Intermediária

Após a etapa 1 se deve construir uma tabela intermediária, está será a base de dados do Google Data Studio.
A tabela intermediária deve possuir o seguinte formato:

https://drive.google.com/open?id=1mR08aO4hAGUMXNiiZRwwB-byecwTwMmc

O campo "CLASSIFICAÇÃO", apresenta os valores conforme a seguinte sintaxe:

=SE(D<7;"DETRATOR";"PROMOTOR")

Onde D="NOTA"




Nesta tabela, se calculou o NPS utilizando os dados compilados na seguinte tabela:

https://drive.google.com/open?id=1VoqhvVu65eJ3jk---y9OJKxvmNbLPg74

Para cálculo do NPS se utilizou a seguinte sintaxe de fórmula:

NPS =(S/$U$5)-(R/U)




3) Google Data Studio

Após se preencher a tabela intermediária, se deve elaborar o dashboard no Google Data Studio com o seguinte layout:

IMPORTANTE: Lembrando que a fonte de dados do Google Data Studio é a aba correspondente a tabela intermediária.

https://drive.google.com/open?id=1fig1ajPRYkGqzJUTRm3kpP0S15AYo9OB

https://drive.google.com/open?id=1zyXOtlFtD1qMVuN_4i5pFch4zLjU_Udc


OBS: No layout mostrado acima houveram alguns erros na elaboração dos campos.


4) Disseminar formulário para entrada padrão de dados

Para se padronizar a entrada de dados deve-se usar um formulário no qual as respostas correspondam aos seguintes campos:

https://drive.google.com/open?id=1K8ti1x8yLIVJFGV_6mzBhV5qRBjTggEb















