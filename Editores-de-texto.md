## Sublime Text

Você pode utilizar o [Sublime Text](https://www.sublimetext.com/) para trabalhar mais facilmente na tradução.

### Configurando o Sublime Text

![Sublime Text](https://media.giphy.com/media/xT1XGKygOUGNSZL9kI/giphy.gif)

Um dos benefícios do Sublime Text, como pode ser visto na imagem acima, é a facilidade como podemos comparar as duas versões do código. Para dividir a tela utilize o comando `Shift+Alt+2`, e para voltar ao normal `Shift+Alt+1`.

### Instalação no Ubuntu

Adicione a PPA que contém, entre outros, o Sublime Text 3:

`sudo add-apt-repository ppa:webupd8team/sublime-text-3`

Atualize seus repositórios>

`sudo apt-get update`

Agora instale o pacote:

`sudo apt-get install sublime-text-installer`

Ou faça todos os passo acima com um único comando:

`sudo add-apt-repository ppa:webupd8team/sublime-text-3 && sudo apt-get update && sudo apt-get install sublime-text-installer`

Com o editor instalado, é importante ter um corretor ortográfico para lhe auxiliar na edição do seu documento. Para tal, é necessário instalar o [Package Control](https://packagecontrol.io/installation) (o comando de instalação deve ser executado no console do editor) para depois instalar o pacote [Dictionaries](https://packagecontrol.io/packages/Dictionaries).

## Atom

Outra alternativa é o editor [Atom](https://atom.io/), que possui a mesma funcionalidade, sendo o processo ainda facilitado através do plug-in [`scroll-sync`](https://atom.io/packages/scroll-sync). No entanto a combinação de ferramentas engasga em arquivos grandes.