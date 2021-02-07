
> Essa é uma tradução, com adaptações, do [PHP Manual Contribution Guide](http://doc.php.net/tutorial/). Leitura necessária para quem deseja realizar contribuições maiores ao manual do PHP.

> O texto aqui difere substancialmente do referido guia em algumas partes, pois esta tradução já inclui os novos procedimentos após a migração de ferramental do SVN para o git. Pessoas com bom domínio de Inglês técnico estão convidadas a enviar *patchs* para ajustar ou sincronizar o guia original na direção de refletir essa migração.

# Introdução

O PHP é bem conhecido por possuir uma documentação excelente. Documentação esta que é criada por voluntários que fazem alterações coletivamente, todos os dias. Este guia foi projetado para as pessoas que trabalham na documentação oficial do PHP.

# Glossário

Esse guia utiliza uma terminologia que você precisa conhecer. Não se preocupe, é simples:

* **autor** - Pessoa que contribui na versão original do manual em inglês;
* **tradutor** - Pessoa que traduz o manual em inglês para outra língua.
* **{LANG}** - O código da linguagem, geralmente o código da língua, podendo estar sufixado por uma variante. Por exemplo, a tradução para Português do Brasil utiliza o código `pt_BR`.

# Entrando para a equipe

Entrar para equipe de Documentação do PHP é um processo simples, mas tem um processo ainda assim. Ele pode ser resumido nos seguintes passos:

## Escrever na *mailing list*

Todas as comunicações oficiais ocorrem em *mailing lists*, portanto você deve se inscrever e comunicar por elas. Mande um "oi" e comente no que está interessado em fazer. Se preferir pode ficar só observando por um tempo, ou ler os arquivos antes, mas não deixe de conversar com a gente.

### Para autores

Você deve escrever uma mensagem para a *maillist* [phpdoc@lists.php.net](mailto:phpdoc@lists.php.net).

### Para tradutores

Para se inscrever na lista da tradução para Português do Brasil mande um email em branco para [doc-pt-br-subscribe@lists.php.net](mailto:doc-pt-br-subscribe@lists.php.net). Para conversar basta mandar emails normais para o endereço [doc-pt-br@lists.php.net](mailto:doc-pt-br@lists.php.net).

### Altere alguns arquivos, crie alguns *patchs* ou *pull requests*

Esse passo é requirido para mostrar que você é um humano de verdade, e que deseja trabalhar e que no geral sabe como fazer isso.

<del>A forma mais simples de iniciar é utilizando o [Online Documentation Editor](https://edit.php.net/), que lhe permite logar com um credencial Facebook/Twitter/Google e editar a documentação. Suas alterações serão revisadas  e eventualmente aceitas por alguém que possua acesso ao SVN.</del> <ins>Não tem ninguém cuidando dos patchs enviados para esse antigo ambiente, considerado desde 2016 como abandonado pela tradução Português do Brasil. A migração SVN-git tornou essa alternativa inviável, já que não funciona desde então.</ins>

Outra forma é editar ou criar arquivos através de um espelho GitHub. A diferença é que é necessário criar uma conta no GitHub, e realizar um *fork* do repositório antes de começar, e cadastrar *pull requests* quando terminar suas alterações.

Caso tenha familiaridade com a ferramenta em linha de comando `git`, há também os roteiros específicos. Os links abaixo remetem a cada um desses roteiros, para você estudar qual melhor se adapta ao seu estilo de trabalho:

* <del>Roteiro do Editor Online</del>
* [Roteiro GitHub](https://github.com/php/doc-pt_br/wiki/Roteiro-GitHub) (web)
* <del>Roteiro do SVN em linha de comando</del>
* [Roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-Git) (linha de comando)

**Nota da tradução:** Esses dois roteiros práticos acima são os que de fato tem de ser utilizados pelos tradutores em Português do Brasil. Tenha isso em mente, mas continue lendo o resto desse guia, pois ele contém varias questões de projeto e estilo, que também devem ser seguidos. Depois de terminar de ler esse guia, escolha um dos roteiros acima, para daí dar os primeiros passos práticos na tradução.

## Obtendo acesso de escrita no `git`

Se você sentir que gostou desse tipo de trabalho, e o está realizando regularmente, existe uma forma mais eficiente que é utilizar o git diretamente. Isso requer uma credencial do site oficial do PHP. Depois de realizar traduções por alguns meses, converse com os tradutores/autores de como solicitar uma.

Mas esse é o último passo. Primeiro é preciso conseguir alterar o manual. A próxima seção explica como obter os fontes do manual e como eles estão estruturados.

# Estrutura dos fontes do manual

## Baixando os fontes

Os fontes do Manual do PHP estão armazenados em um repositório git. Você não precisa de um acesso especial para realizar o `clone` (cópia local dos arquivos), mas precisará de tal acesso se quiser enviar alterações ao servidor. Esse tutorial assume que você tem um conhecimento básico do git. Caso contrário você a respeito dessa ferramenta com no livro <ins>[Pro Git](https://git-scm.com/book/en/v2).

**Tradução Português do Brasil:** Se é a primeira vez lidando com o git, pode também consultar o guia prático e extremamente resumido disponível em [rogerdudler.github.io](https://rogerdudler.github.io/git-guide/index.pt_BR.html).

Para baixar os arquivos do manual, utilize os seguintes comandos:

```
mkdir phpdoc
cd phpdoc
git clone https://github.com/php/doc-base.git doc-base
git clone https://github.com/php/doc-en.git   en
```

Caso queira trabalhar com uma tradução, execute também:

```
git clone https://github.com/php/doc-{LANG}.git {LANG}
```

Estes comandos criarão um diretório chamado `phpdoc`, que você pode mudar para o que desejar. Esse diretório irá conter uma pasta com os fontes em inglês e uma pasta chamada `doc-base`, contendo alguns utilitários.

Caso vá trabalhar exclusivamente com ferramentas online esse passo não é necessário, pois esses arquivos estarão disponíveis nas próprias ferramentas.

Os comandos acima puxam os fontes de repositórios espelhos, que são a porta de entrada oficinal para contribuições ao manual de pessoas sem uma credencial no site oficial do PHP. Os editores e tradutores com credenciais podem fazer o checkout diretamente contra os repositórios originais, a saber: `git@git.php.net:/doc/base.git` e `git@git.php.net:/doc/en.git`. Links dos repositórios origem das traduções podem ser obtidos no [repositório gitweb do PHP](http://git.php.net/?a=project_list;pf=doc).

A sequência de comandos completa para quem por exemplo vai trabalhar no manual em Português do Brasil é o seguinte:

```
mkdir phpdoc
cd phpdoc
git clone https://github.com/php/doc-base.git  doc-base
git clone https://github.com/php/doc-en.git    en
git clone https://github.com/php/doc-pt_br.git pt_BR
php doc-base/configure.php --with-lang=pt_BR
```

## Estrutura de arquivos

A estrutura dos arquivos fontes do manual é bem intuitiva. A parte mais complicada é a documentação das extensões, que são a maior parte do manual, dado que todas as funções são agrupadas como extensões.

A documentação das extensões estão localizadas em pastas com nome `/phpdoc/{LANG}/reference/EXTENSION_NAME/`. Por exemplo, a documentação da extensão calendário existe na pasta `/phpdoc/{LANG}/reference/calendar/`. Lá você encontrará vários arquivos.

* `book.xml` - Funciona como um container da extensão, possuindo um prefácio.

* `setup.xml` - Inclui instruções de instalação e documentação sobre configuração.

* `constants.xml` - Lista todas as constantes que a extensão declara, se houver.

* `configure.xml` - Essas informações geralmente existem no arquivo `setup.xml`, mas se esse arquivo existir ele é automagicamente incluído no `setup.xml`.

* `examples.xml` - Exemplos variados da extensão.

* `foo.xml` - Pode ser qualquer coisa relacionada a extensão. Nesse caso é preciso incluí-lo explicitamente através do book.xml.

Uma extensão procedural também possuirá:

* `reference.xml` - Container para as funções, raramente contém informações.

* `functions/` - Pasta com um arquivo XML por função que a extensão declare.

Uma extensão orientada à objetos conterá:

* `classname.xml` - Container para os métodos definidos na classe, contendo também informações básicas sobre a mesma.

* `classname/` Pasta que contém um arquivo XML por método que a classe declare.

Há alguns outros arquivos importantes, não relacionado às extensões.

* `{LANG}/language-defs.ent` - Contém traduções de *entities* utilizados pela linguagem. Por exemplo, os prefixos de capítulos, mas você deve colocar entities utilizados somente por sua linguagem aqui.

* `{LANG}/language-snippets.ent` - Trechos de XML mais longos, traduzidos para a linguagem. Coisas repetitivas como alertas, notas, etc.

* `{LANG}/translation.xml` - Esse arquivo é utilizado para ser um repositório central das traduções, contendo um curto texto introdutório e uma lista de pessoas. Esse arquivo não existe na árvore em Inglês.

## Somente para traduções

Se algum arquivo não existe na sua tradução, o equivalente em Inglês será utilizado na compilação do manual. Isso significa que você *não deve colocar arquivos sem tradução* nos diretórios da tradução. Isso causará confusão na compilação, e poderá fazer que alguns utilitários parem de funcionar.

Alguns arquivos que existem nos fontes originais não devem ser replicados na tradução. Ou por serem arquivos que só contém dados estruturais, sem texto traduzível (arquivos `/reference/*/entities.*.xml`), ou ainda por serem arquivos gerados automaticamente (por exemplo, `/reference/*/versions.xml`). Para lembrar, só devem ser acrescentados na tradução os arquivos *modificados* por texto traduzido, e não se deve replicar arquivos sem alteração alguma. *Patchs* com arquivos inalterados serão recusados recusados.

# Editando os fontes do manual

Quando for editar os fontes do manual, você tem de lembrar de algumas coisas:

* Utilize somente a codificação UTF-8
* Siga o guia de estilo (abaixo)

## Editando arquivos existentes

Abra os arquivos e altere o texto. Simples assim.

## Adicionando nova documentação

Para adicionar novos arquivos na documentação original, há algumas opções automatizadas para extensões, explicadas no [PHP Manual Contribution Guide](http://doc.php.net/tutorial/editing.php).

Arquivos inexistentes na tradução mas que existem no original em Inglês, basta criar o arquivo com o mesmo nome,  no mesmo caminho relativo a partir de `phpdoc/{LANG}`. O processo de tradução em si é mais longo, e uma das linhas do arquivo original tem de ser [alterada nas traduções](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o).

## Validando suas alterações

Cada vez que fizer alterações nos fontes da documentação, seja no Inglês ou numa tradução, você deve validar essas alterações para garantir que o manual esteja compilando sem erros. O script [configure.php](http://git.php.net/?p=doc/base.git;a=blob;f=configure.php;hb=HEAD) contido no repositório [base](http://git.php.net/?p=doc/base.git;a=tree) realiza essa validação. O que você deve fazer é executá-lo:

```
cd phpdoc
php doc-base/configure.php --with-lang={LANG}
```

Caso esteja validando os fontes originais você pode omitir a opção `--with-lang`. Quando o processamento acima termina com a mensagem `All good. Saving .manual.xml… done.` então o documento é válido, e você pode então submeter as alterações.

## Enviando suas alterações

Se você tiver permissão de escrita no git (*commit karma*), você mesmo pode enviar as alterações diretamente. Caso não possua, as alterações podem ser enviadas dos outros canais:

* **Espelho GitHub:** Realizando um [*pull request* a partir do seu *fork*](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork) tudo pela interface web GitHub;

* **git em linha de comando:** Realizando um `commit` local, seguido de um `push` contra o seu *fork*, e depois abrir um [*pull request*](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork) contra o repositório espelho;

* **Autores e tradutores:** realizar o `commit` local e `push` diretamente contra os repositórios oficiais.

Atenção deve ser dispensada na hora de formular a mensagem que acompanha os commits. É utilizado o seguinte padrão comum:
```
Primeira linha, com brevíssima descrição

Separado por uma linha em branco, uma longa descrição opcional,
sendo normalmente utilizado texto Markdown simples, com linhas
limitadas a 70 caracteres ou menos.

Linha final de comandos automáticos.
```
A linha final aceita comandos na forma:
* `Fix #nnnnn: Bug title` -- Automaticamente fecha o respectivo bug no [bugtracker](https://bugs.php.net/);
* `Closes GH-nnn` -- Automaticamente fecha um *issue* no GitHub associado.

## Visualizando as alterações online 

A documentação é compilada toda noite às 23:00 CST, e então sincronizada em vários sites espelho. Um site espelho especial está disponível no link [docs.php.net](http://docs.php.net/), onde a compilação do manual é atualizada a cada seis horas. Se algum erro ocorrer, a mensagem é encaminhada para a lista apropriada (`doc-{LANG}@lists.php.net`). Os logs das compilações estão disponíveis no endereço [http://doc.php.net/logs/](http://doc.php.net/logs/).

# Guia de estilo

## Requisitos técnicos

* Todos os arquivos **devem** estar codificados utilizando UTF-8 sem BOM

* Utilizar somente fins de linha estilo Unix (`\n`)

**Observação**: Esses requisitos já são cumpridos pelos ferramentas online. Se aplicam especificamente para quem faz edições offline.

## Comprimentos de linha

**Fontes em Inglês:** Tente fazer com que as linhas no XML tenham 80 letras ou menos. Esse é um requisito suave, com 100 letras sendo o máximo aceitável. Isto facilita por deixar os *diffs* simples, o que é muito útil aos tradutores de todas as linguas. Então siga essa regra cuidadosamente.

**Fontes traduzidos:** Nas traduções é sugerido um outro estilo. Tente fazer com que o arquivo traduzido tenha o mesmo *número de linhas* que o arquivo original. Em particular, que as linhas contenham quase as mesmas tags nas mesmas linhas, nem que para isso as linhas fiquem bem mais compridas que as linhas do texto original. Isso porque o Inglês é uma língua bem sucinta, de forma que as linhas traduzidas tendem a serem bem maiores. Manter o mesmo número de linhas, e as *tags* quase nas mesmas linhas entre original e tradução ajudam enormemente no processo de *atualização* das traduções, que é a maior parte do esforço.

## *Whitespaces*

No XML faça endentação do código utilizando um espaço apenas. Não use tabulações. Para exemplos de código PHP utilize quatro espaços para endentação, pois os exemplos devem aderir ao [PEAR Coding Standards](http://pear.php.net/manual/en/standards.php).

## Pontuação

**Fontes em Inglês**: Pontuação no Manual do PHP segue as regras gramaticais anglófonas. Quando escrevendo sentenças sequenciais, como descrições de funções, pontuação normal deve ser utilizada. Listas, títulos, e fragmentos de sentenças não devem ser pontuadas com ponto final. Sentenças não devem ter dois espaços entre si. Vírgulas e apóstrofos devem ser utilizados apropriadamente.

**Fontes em Português**: O mesmo se aplica, porém utilizando as regras do último Acordo Gramatical. Em específico, não é comum em Português que o conectivo *e* seja precedido de vírgula (ao contrário do parágrafo acima, onde foi copiado o estilo em Inglês) e adjetivos e outros qualificativos precedem o substantivo (sendo que o Inglês adota o inverso).

## Personificação

O Manual do PHP é um documento técnico, e assim deve estar escrito. O uso de "você" é comum no manual, o que o deixa com uma aparência pouco profissional. Somente é permitido a personificação em duas seções: o Tutorial e nas FAQs.

**Exemplo incorreto:** `Você pode utilizar o segundo parâmetro opcional para indicar tags que não devem ser eliminadas.`

**Exemplo correto:** `O segundo parâmetro opcional pode ser utilizado para indicar tags que não devem ser eliminadas.`

## Cronologia

* Quando se referindo a uma versão específica do PHP, não use "desde". Utilize "a partir de".
* Nos changelogs, versões superiores do PHP são mencionadas primeiro.
* Se um changelog se aplica a várias versões do PHP, liste-as separadas por vírgula, a menor aparecendo primeiro. Por exemplo: `<entry>5.2.11, 5.3.1</entry>`

## Gramática geral

**Fontes em Inglês:** O Manual do PHP deve ser escrito com particular atenção à gramática Inglesa. Contrações devem ser utilizadas apropriadamente. Atenção especial deve ser dedicada a construção de sentenças utilizando preposições (no caso, sentenças não devem se encerrar utilizando preposições).

**Fontes em Português:** A gramática a ser seguida é do último Acordo Ortográfico.

## Termos no Manual do PHP

Vários termos não ingleses, técnicos, são utilizados no corpo do manual, sem uma indicação do estilo apropriado a ser utilizado. A lista disponível no [tutorial em inglês](http://doc.php.net/tutorial/style.php) serve para clarear a questão.

Em Português, alguns termos são traduzidos, alguns não. Termos antigos normalmente utilizados na área não são traduzidos (por exemplo: *string*), enquanto que termos com equivalentes comuns são traduzidos (por exemplo: função, exceção), e termos pouco comuns são mantidos no original mesmo que sejam recentes (*thread*, *prefork*).

Infelizmente não existe uma distinção clara ou vocabulário padronizado do que traduzir ou não, então isso fica por conta da sensibilidade do tradutor. Em último caso, evita-se traduzir os termos quais se espera encontrar numa conversa entre profissionais de informática, em vez da tradução visando um completo iniciante. Por exemplo: *thread* em vez de encadeamento, *trait* em vez caraterística, e assim por diante.

# Apêndices

O [PHP Manual Contribution Guide](http://doc.php.net/tutorial/) contém uma série de apêndices, com informações pontuais. Replicar aqui os dados específicos é contraproducente. A seguir é dado um resumo dessas informações, mas fica a sugestão de ler o texto original.

O primeiro apêndice é uma [FAQ](http://doc.php.net/tutorial/faq.php), com informações pertinentes sobre como documentar uma nova extensão, commitar ou não texto padrão, o que fazer se o `configure.php` cair por segfault, como fazer links para métodos de classe, como documentar informações de versionamento, links externos, formatação de notas, documentação de parâmetros opcionais, como lidar com texto repetitivo, e como configurar o git.

Essas são questões mais pertinentes aos editores dos originais do manual. De pertinente à tradução é a FAQ **Do I need to edit these entities&ast; files?**. A resposta é não. Arquivos cujo conteúdo é apenas uma lista de *entities* XML são gerados automaticamente, e não devem ser traduzidos. Mesmo que tal arquivo seja editado manualmente no original (ou seja, está adicionado no git) ele não deve ser replicado na tradução.

O segundo apêndice contém detalhes do processo de [compilação do manual](http://doc.php.net/tutorial/builds.php). Horários de sincronização entre espelhos, nomes das máquinas e seus responsáveis, quais linguagens são compiladas ou estão desativadas e afins.

O terceiro apêndice é bem interesse, e merece uma leitura: [Porque nós nos importamos com espaços invisíveis](http://doc.php.net/tutorial/whitespace.php). Esse é um padrão que é seguido à risca nos originais, mas que infelizmente nas traduções o negócio é bem mais relaxado. Vale a pena conhecer, e mais, praticar, como uma forma de gerar *diffs bonitos*, e assim ser mais *respeitado* nas comunidades open source.

O [penúltimo apêndice](http://doc.php.net/tutorial/user-notes.php) é um guia de como lidar com as notas de usuário, sua moderação e/ou inclusão no manual. Caso já tenha uma credencial PHP.net, a moderação das notas de usuário é um trabalho sem fim, assim como a própria tradução do manual, e toda ajuda é bem vinda.

O [último apêndice](http://doc.php.net/tutorial/local-setup.php) ensina como levantar um ambiente de compilação e visualização da documentação, ou seja, como recriar os manuais a partir dos fontes, e como criar um espelho da documentação. Mais interessante para quem quer ver o resultado final das traduções, ou para quem está trabalhando especificamente alterações na parte visual do manual.

# Para Autores e Tradutores

Os autores e tradutores oficiais, que possuam credencial PHP.net podem realizar os procedimentos diretamente contra os repositórios oficias. Segue uma pequena compilação de procedimentos para esse grupo.

1. A autenticação com o repositório git oficial se dá inteiramente por conexões criptografadas. Você deve depositar sua chave SSH pública (arquivo `id_rsa.pub`) em seu perfil no sistema [master.php.net](https://master.php.net/manage/users.php).

2. O clone deve ser realizado diretamente pelo protocolo nativo git, deixando a opção do acesso por `https://` somente se necessário:

```
mkdir phpdoc
cd phpdoc
git clone git@git.php.net:/doc/base.git      doc-base
git clone git@git.php.net:/doc/en.git        en
git clone git@git.php.net:/doc/doc-pt_br.git pt_BR
```

3. O desenvolvimento da documentação ocorre basicamente no `master/main/trunk`, de forma que um simples `git push` é suficiente para publicar as atualizações, embora isso possa ocasionalmente esbarrar em conflitos que então necessitem de merges e rebases mais complicados. Nada impede que você trabalhe em branchs no ambiente local, branchs esses abandonados logo após um `push`. Mas aí fica a solicitação de squashar os commits locais, realizando pushs mais atômicos.

4. Após revisar o pull request, baixe-o e teste-o localmente: 

> Os comandos a seguir foram pouco testados. Agradeço comentários por email ou issues comentando sobre eficácia, problemas e alternativas.

```
(cd pt_BR; curl https://github.com/php/doc-pt_br/pull/[prnumber].diff | git am)
php doc-base/configure.php --with-lang=pt_BR --silent --enable-xml-details
```

Para enviar as alterações, os seguintes comandos. Acrescentar `Closes GH-nnn.` no final do texto fecha o *pull request* automaticamente.

```
git commit --am // Add Closes GH-prnum
git push
```

Esses comandos vão primeiro solicitar o texto da mensagem, usando o editor padrão, normalmente o `vim`. Se você nunca ouviu falar dom [Vim](https://www.vim.org/), fica a sugestão de executar o comando a seguir para alterar para um editor mais simples:

```
git config --global core.editor "nano"
```