## Introdução

Este roteiro é destinado àqueles que querem contribuir com o manual do PHP utilizando o `git` em linha de comando. É especificamente destinado aos que preferem esse ambiente em particular, mas também àqueles que pretendem se tornar tradutores permanentes do manual.

Para contribuições esporádicas ou sem instalação de ferramentas veja o roteiro de como realizar contribuições pela [interface web do GitHub](https://github.com/php/doc-pt_br/wiki/Roteiro-web).

> **AVISO:**: Boa parte dos comandos `git` abaixo não foram revisados, e usam um fluxograma adaptado de várias fontes. Caso você seja um usuário proficiente do `git`, solicitamos a revisão e contribuição dos comandos abaixo. Os scripts abaixo tentam superar a questão de falta de familiaridade com o git e outros tantos comandos utilizados em paralelo (um `conf.sh` que somente baixa dados e roda o teste, `push.sh` que squash+push, e `wipe.sh` para apagar alterações locais e fazer um rebase).

## Procedimento geral

Para contribuir com o manual são quatro passos, assim resumidos:

1. Baixar ou atualizar os arquivos fontes;
2. Traduzir ou sincronizar uma tradução;
3. Validar a consistência do manual;
4. *Commit*, *push* e *pull request*.

Embora seja possível utilizar ambientes Windows e outros para traduzir o manual, o ambiente explicado aqui é um Linux (especificamente Debian/Ubuntu), dada a facilidade de instalação (ou virtualização) dessa distribuição em particular.

### Passo Zero: *Fork* e obtendo os fontes

Os fontes oficiais são gerenciados nos [repositórios GitHub oficiais](https://github.com/php/). Autores e tradutores com acesso podem operar contra o repositório oficial diretamente. Para utilizar esse roteiro sem acesso (o caso mais comum), é preciso ir no repositório `doc-pt_br` e realizar um [*fork*](https://github.com/php/doc-pt_br/fork).

É necessário também que o `git` em linha de comando esteja instalado no computador. Num terminal, verifique a instalação:

```
git --version
```

Caso não esteja instalado, execute:

```
sudo apt-get install git
```

Depois é preciso baixar os fontes uma única vez. Para tanto, execute:

```
# Configurações iniciais

GU="seu_login_github_aqui"

# Primeira baixa de arquivos

mkdir phpdoc
cd phpdoc

git clone git@github.com:php/doc-base.git  doc-base
git clone git@github.com:php/doc-en.git    en
git clone git@github.com:$GU/doc-pt_br     pt_BR

# Conjunto de scripts para facilitar o dia a dia

ln -s pt_BR/.tools/test/all.sh  all.sh
ln -s pt_BR/.tools/test/conf.sh conf.sh
ln -s pt_BR/.tools/test/diff.sh diff.sh
ln -s pt_BR/.tools/test/find.sh find.sh
ln -s pt_BR/.tools/test/gind.sh gind.sh
ln -s pt_BR/.tools/test/open.sh open.sh
ln -s pt_BR/.tools/test/push.sh push.sh
ln -s pt_BR/.tools/test/test.sh test.sh
ln -s pt_BR/.tools/test/trim.sh trim.sh
ln -s pt_BR/.tools/test/wipe.sh wipe.sh

# Configurando o fork como uma fonte de atualizações
# (pular esse passo quem tiver o acesso direto)

git -c pt_BR remote add upstream https://github.com/php/doc-pt_br
git -c pt_BR remote set-url --push upstream /dev/null
git -c pt_BR config pull.rebase true
git -c pt_BR pull
```

Isso irá criar uma pasta `phpdoc` no mesmo diretório que os comandos forem executados. Todo o ambiente de tradução está configurado aqui. Para entrar na pasta e ver o seu conteúdo:

```
cd phpdoc
ls
```

Haverá três diretórios aqui:

* **doc-base**: Contém *scripts* e outros arquivos necessários para a compilação do manual.
* **en**: Contém os originais do manual, em inglês.
* **pt_BR**: Contém as traduções do manual, especificamente a tradução para português do Brasil.

Você somente vai mexer com arquivos dentro de `pt_BR`. Para ver se tudo deu certo, faça um `(cd pt_BR; git status)`, qual deve retornar algo como:

```
No ramo master
nada a submeter, diretório de trabalho vazio
```

Apesar da mensagem "vazio", isso é sinal que deu tudo certo. Os passos acima serão feitos uma única vez. O procedimento normal é uma repetição dos passos seguintes.

### Passo 1: Atualizando os fontes

Para trabalhar a partir dos fontes mais atuais possíveis, sempre comece o dia com a sequência a partir do seu diretório `phpdoc`:

```
#!/bin/bash
(cd doc-base; git pull)
(cd en;       git pull)
(cd pt_BR;    git pull)
(cd pt_BR;    git status)
```

Isso vai atualizar todos os repositórios git e baixar no seu fork quaisquer alterações realizadas no repositório espelho. Após atualizar é interessante também executar o seguinte:

```
php doc-base/configure.php --with-lang=pt_BR --enable-xml-details
```

Esse script verifica a integridade dos fontes XML. Está tudo bem se no final aparecer um gatinho em ASCII art. Se acabar em erro o jeito é trabalhar no erro primeiro, já que começar com o manual inconsistente impede de realizar o passo 3.

Para facilitar o dia a dia, esses dois procedimentos comuns estão consolidados em dois scripts já instalados pelos passos acima. A saber:

* `all.sh`: Atualiza os fontes, recompila o manual e gera um revcheck.html local.
* `conf.sh`: Atualiza os fontes e recompila o manual

### Passo 2: Traduzir ou atualizar um arquivo

O manual do PHP é um documento enorme, e trabalho não falta. Você pode escolher que tipo de contribuição realizar. Em ordem de [prioridade](https://github.com/php/doc-pt_br/wiki/Prioridades):

* Lista de arquivos [desatualizados](http://doc.php.net/revcheck.php?p=files&lang=pt_br).
* Lista de arquivos [sem rastreamento](http://doc.php.net/revcheck.php?p=misstags&lang=pt_br).
* Lista de arquivos [abandonados](https://github.com/search?q=repo%3Aphp%2Fdoc-pt_br+path%3A*.old&type=code)
* Lista de arquivos [não traduzidos](http://doc.php.net/revcheck.php?p=missfiles&lang=pt_br).

Os links acima apontam para uma listagem que pode estar desatualizada. Para conseguir uma relação atualizada, você pode criar um `revcheck.html` localmente, executando:

```
php doc-base/scripts/revcheck.php pt_BR > revcheck.html
xdg-open revcheck.html
```

O script `all.sh` já faz esse passo, então ele é script bom para começar um dia de tradução.

O processo de tradução em si é bem simples. Arquivos originais e traduzidos têm os mesmos caminhos relativos, mudando apenas a pasta inicial, `en` ou `pt_BR`. No caso de arquivo inexistente na tradução, basta copiar ele do `en` para `pt_BR`, mantendo o caminho interno. Depois é abrir ambos os arquivos, original e tradução, copiar o XML em inglês e traduzir a parte texto, preservando *tags* e comentários XML.

O script `open.sh` facilita em muito esse procedimento de ficar abrindo o mesmo arquivo em duas pastas diferentes.

<!-- TODO: Adaptar open.sh para usar o editor configurado no git, ou gedit/KDE equivalente por default, e por fim descrever essa funcionalidade do open.sh de respeitar o editor configurado nesse ponto do roteiro -->

**Dica 1:** Veja como [configurar um editor de texto simples](https://github.com/php/doc-pt_br/wiki/Editores-de-texto), que permita abrir os arquivos lado a lado ou que permitam alternar abas rapidamente via teclado. Abrir arquivos lado a lado ajuda na hora de novas traduções, e o rápido alternar abas permite descobrir alterações estruturais "no olho".

**Dica 2:** Tente preservar a [quantidade linhas igual entre os dois arquivos, além de manter as tags estruturais nas mesmas linhas entre original e tradução](https://github.com/php/doc-pt_br/wiki/Guia-de-edi%C3%A7%C3%A3o-do-manual#comprimentos-de-linha). Isso fará muita diferença depois, na hora de atualizar as traduções. É muito mais fácil detectar o que é preciso atualizar quando essa “compatibilidade estrutural” é preservada.

### Passo 3: Atualizar a tag de revisão


<!-- O texto a seguir é copiado do wiki:"Tag de revisão". Mexer lá primeiro, e depois replicar aqui -->
<!-- COMEÇO DO TEXTO COPIADO de wiki:"Tag de Revisão" -->


Os arquivos **originais** podem conter um comentário XML bem no começo do arquivo, com o seguinte texto:

```
<!-- $Revision:$ -->
```

Nos **arquivos traduzidos** essa linha deve ser **substituída** por uma linha no formato:

```
<!-- EN-Revision: hhhh Maintainer: xxxx Status: ssss --><!-- CREDITS: zzzz,yyyy,xxxx -->
```

Onde:

* `hhhh`: É o hash **completo** do arquivo em **inglês** que aparece nas [ferramentas de documentação](https://github.com/php/doc-pt_br/wiki/Prioridades).
* `xxxx`: É o apelido do tradutor que se responsabiliza em manter esse arquivo atualizado. Informar sua credencial php.net, ou seu login no GitHub, ou ainda `none` ou `_` caso seja uma contribuição esporádica (explicado abaixo).
* `ssss`: É um código de status, explicado abaixo.
* `zzzz,yyyy,xxxx`: Uma relação de todas as pessoas que trabalharam no arquivo, incluindo você. Logins separados por vírgula.

Os valores previstos para o `Status` são:

* `ready`: Significa que a tradução está pronta.
* `rev`: Significa que a tradução está pronta, mas que o tradutor solicita que outra pessoa revise.
* `wip`: Sigla de *work in progress*, uma tradução que está no meio do caminho. Entre em contato *maintainer* do arquivo ou discuta a situação na lista, caso encontre um arquivo ainda `wip` depois de muito tempo. **Arquivos `wip` são altamente desencorajados na tradução brasileira.**

Basicamente o que você faz é atualizar o texto traduzido, sincronizar o hash conforme a [ferramenta de controle](https://github.com/php/doc-pt_br/wiki/Prioridades), acrescentar seu login na lista `CREDITS:`.

Você pode também preencher seu login em `Maintainer:`, caso queira puxar para si a responsabilidade de manter o arquivo atualizado. Tome o cuidado de verificar se o nome do `Maintainer` anterior está na lista de `CREDITS`, e se não tiver, acrescente-o também, antes do seu. Arquivos com o `Maintainer` preenchido com `none` ou `_` não tem um `Maintainer` designado, e podem ser livremente alterados. Arquivos desatualizados a mais de 90 dias também podem ser mexidos livremente, mesmo com `Maintainer` preenchido, e nesses casos qualquer outro tradutor pode também puxar o `Maintainer` para si.

Pode ocorrer do arquivo original não conter uma linha com `<!-- $Revision:$ -->`. Nesses casos, as tags comentário de revisão e crédito devem ser colocadas ao final da primeira linha.

**Observação:** Os scripts de monitoração das traduções utilizam expressões regulares bem simples para ler a tag de revisão, então os espaços, ordem e formato geral das tags precisam ser exatamente como nos exemplos acima. De outra forma o script não rastreia corretamente as traduções.


<!-- FIM DO TEXTO COPIADO de wiki:"Tag de Revisão" -->


### Passo 4: Validar a consistência do manual

Antes de fazer um `push` no seu repositório ou enviar um *pull request* ao repositório espelho, é estritamente necessário validar se a alteração não quebra a compilação do manual. Isso é feito através do comando:

```
php doc-base/configure.php --with-lang=pt_BR --enable-xml-details
```

Caso tenha definido o arquivo `conf.sh` acima, basta executá-lo. E daí vem a segunda regra geral: **Antes de gerar o patch atualize e valide.**

Ou o que é mais fácil de lembrar: **Sempre execute o `./conf.sh`, ao começar ou acabar!**

**Observação 1:** O `conf.sh` atualiza o manual antes de compilar. Isso pode ser bom por um lado (melhora a certeza que o manual compilará *depois* que enviar suas alterações), mas pode ter o efeito colateral de quebrar a *sua compilação local* por causa de alguma *alteração de terceiros*. Isso dificulta o problema de separar se a quebra é por conta de alguma alteração sua ou de algo que foi trazido na atualização. Mas não tem muita escapatória. Ninguém vai aplicar um patch com o manual quebrado, menos vai aplicar um patch que aparentemente quebre a compilação do manual, então melhor correr atrás e ter o manual sempre validando.

**Observação 2:** Existe uma maneira de [visualizar suas alterações localmente](http://doc.php.net/tutorial/local-setup.php), sem esperar a publicação no site oficial. Mas isso também exige a instalação de um *toolchain* bem mais complicado. É bem possível conviver só validando o manual localmente, e revisar o resultado visual direto no servidor [http://docs.php.net/manual/pt_BR/](http://docs.php.net/manual/pt_BR/), um mirror que é atualizado a cada seis horas. Caso a alteração não apareça aqui depois desse tempo, pode ter ocorrido algum problema na compilação automática do manual, e os [logs](http://doc.php.net/logs/) devem ser verificados.

### Passo 5: Envio do seu trabalho

Após realizar as alterações desejadas, execute um `./conf.sh` para verificar a lista de arquivos modificados, e ver se não teve alguma coisa inesperadamente alterada.

Para enviar suas alterações você deve executar uma sequência de passos bem detalhada:
1. Fazer um pull & merge do repositório remoto;
2. Acrescentar todos os arquivos novos e modificados no *staging* do git;
3. Criar um commit com uma mensagem com as modificações do *staging*;
4. Fazer um push desse commit local, o publicando no repositório remoto.
5. Fazer um pull request, no GitHub.

Os passos locais estão automatizados no script `./push.sh`, que aceita um único parâmetro, a mensagem a ser definida no commit, e pode ser invocado assim:
```
./push.sh "Atualiza arquivo caminho/do/arquivo.xml"
```
Ou ainda:
```
./push.sh "Atualiza arquivos de caminho/interno/"
```
A mensagem pode ser um simples `Update translation.` no caso de atualizações de texto traduzido, mas deve ser bem mais detalhada no caso de alterações em scripts. No [guia de edição](https://github.com/php/doc-pt_br/wiki/Guia-de-edi%C3%A7%C3%A3o-do-manual) há uma descrição de como escrever mensagens melhores, que inclusive disparam procedimentos automatizados.

Com isso, suas alterações foram encaminhadas ao seu fork particular. O último passo é criar um *pull request* com essa alterações, de forma que as alterações com o seu *fork* sejam encaminhadas para revisão no repositório oficial. Caso não sabia como fazer isso, veja os detalhes em [1](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests), [2](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) e [3](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork).

### Sincronizar o *fork*

Pode acontecer do seu repositório ficar dessincronizado. Isso ocorre porque na prática são dois repositórios completamente separados, ainda que tenham uma história em comum, e porque o repositório oficial continua recebendo alterações de outras pessoas, o que acaba não refletido no seu *fork*.

Assim, após o seu *pull request* ser aceito, ou antes de começar uma nova tradução, é importante sincronizar o seu *fork*. Esses passos, que ocorrem no GitHub, estão descritos no final do [roteiro web](https://github.com/php/doc-pt_br/wiki/Roteiro-web#depois-que-o-seu-pull-request-%C3%A9-aceito).

### Considerações finais

Ufa!

Parece muita coisa, e da primeira vez deve dar medo. Mas não se preocupe. Depois que fizer um ou duas vezes, fica bastante automático, e o medo desaparece.

E é isso. Terminou, daí é [GOTO 1](#passo-1-atualizando-os-fontes).

## Resolvendo a mensagem `commits ahead` no seu fork

Depois de algum tempo, você pode notar que o seu repositório fork no GitHub apresenta a mensagem `This branch is N commits ahead`, mesmo após todas as suas alterações terem sido aceitas e todos os repositórios estarem sincronizados. Uma (longa) explicação das causas dessa eterna dessincronização é dada [neste link](http://www.bacci.com.br/andre/blog/2024/11/github-commits-ahead-after-merge/), mas aqui focaremos apenas em como fazer a mensagem sumir.

Só adianto que se tratam de alterações em princípio destrutivas, e por isso mesmo que só devem ser realizadas no seu repositório fork, e nunca contra os repositórios oficiais. Aviso dado, bora lá. Os comandos para remover a mensagem são os seguintes, separados em três blocos:

```
git fetch upstream

git switch master
git rebase -s ours upstream/master

git push  --force origin +master
```

O primeiro comando apenas baixa dados do repositório oficial no seu fork. Se ele falhar, veja e reexecute os comandos relacionados a `upstream` mencionados na seção "Configurações iniciais".

O segundo grupo de comandos já envolve alterações destrutivas. No caso o `rebase` reescreve os commits no histórico local, e isso dessincroniza o fork GitHub do seu clone local. O sinal que as coisas deram certo é o `rebase` terminar com a mensagem `Successfully rebased and updated refs/heads/master.` Caso alguma coisa dê errado, basta executar um `git rebase --abort`, que tudo volta como antes.

Por fim, o `git push --force` sobrescreve o ramo `master` do repositório remoto `origin` com os dados locais, efetivamente apagando dados no repositório remoto. O repositório `origin` deve ser o seu fork GitHub no caso, e é criado automaticamente pelo `git clone`. Note que entre os comandos de configuração, tomamos o cuidado de invalidar a URL de push de `upstream`, e assim evitar acidentes.

Porém isso não evita a rota destrutiva que tradutores com acesso direto *sempre possuem*, então as pessoas com acesso direto deve tomar cuidados redobrados, de somente executar esses comandos em checkouts de repositórios secundários (ou melhor ainda, nunca executar esses comandos).