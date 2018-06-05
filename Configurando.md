Para começar um projeto com node é preciso estar com **Node.JS** e o **NPM** instalado na máquina. Ambos podem ser baixados através do site https://nodejs.org/en/

Comece abrindo o terminal e verificando se o Node e o NPM estãO instalados. Para isso, basta executar os seguintes comandos:
* `node -v`
* `npm -v`

Em seguida, crie o diretório onde seu projeto será instalado:
* `mkdir node-project`
* `cd node-project`

Com o diretório onde iniciará a aplicação criada, faça então a instalação do Express:
* `npm install -g express` (`-g` instala express globalmente na nossa máquina)

Agora basta iniciar a aplicação:
* `npm init -y`

ps: Ao iniciar a aplicação, você precisará inserir algumas especificações do seu projeto, mas é possível ignorar, apenas deixando em branco até a confirmação de criação do projeto ou utilizando o comando `-y`.

E assim a nossa aplicação está pronta para começar. No futuro você poderá precisar instalar outras dependências, como o **mongoose**, **nodemon** e outros de sua preferencia e necessidade.

* `npm install mongoose`
* `npm install nodemon`

