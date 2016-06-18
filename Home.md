## Portal Melhor idade

Portal melhor idade é uma ONG criada para auxiliar idosos. Fundada em 2016, possui 12 colaboradores trabalhando integralmente no projeto.

Instruções para usar a aplicação:
- Crie o banco de dados  
Utilize o arquivo SQL "CreateDB_Tables.sql" que esta na pasta Config.

* Configuração Composer e mPDF:
1 - Instale o Composer via terminal na pasta raiz do projeto, com o comando: "curl -sS https://getcomposer.org/installer | php";

2 - Crie um arquivo do tipo JSON, com o nome "composer.json", na raiz do projeto. O Corpo do arquivo devera ser:
`{`
    `"name": "Nome do projeto",`
    `"description": "Breve descrição do que a aplicação se propoe a fazer",`
    `"authors": [`
        `{`
            `"name": "Seu nome",`
            `"email": "seu-email@seu-dominio.com"`
        `}`
    `],`
    `"require": {`
        `"php": ">=5.2.8",`
        `"mpdf/mpdf" : "6.*"`
    `}`
`}`

3 - Execute o comando "php composer.phar install" na pasta raiz do projeto;
4 - Obs.: O comando php composer.phar install é utilizado somente uma vez em seu repositório. Para qualquer alteração do composer.json que caracteriza-se como uma nova dependência ou remoção de uma existente deve ser utilizado o comando php composer.phar update. 

Informações: 
- Banco de dados: Usuario: root / Senha: 123456