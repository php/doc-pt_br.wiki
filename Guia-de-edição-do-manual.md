
> Essa é uma tradução, com adaptações, do [PHP Manual Contribution Guide](http://doc.php.net/tutorial/). Caso queira contribuir com os arquivos originais em inglês, deve-se utilizar o manual original.

# Introdução

O PHP é bem conhecido por possuir uma documentação excelente. Documentação esta que é criada por voluntários que fazem alterações coletivamente, todos os dias. Este guia foi projetado para as pessoas que trabalham na documentação oficial do PHP.

# Glossário

Esse guia utiliza uma terminologia que você precisa conhecer. Não se preocupe, é simples:

* **autor** - Pessoa que contribui na versão original do manual em inglês;
* **tradutor** - Pessoa que traduz o manual em inglês para outra língua.
* **{LANG}** - O código da linguagem, geralmente o código da língua, podendo estar sufixado por uma variante. Por exemplo, a tradução para Português do Brasil utiliza o código `pt_BR`.

# Entrando para a equipe

Entrar para a equipe de Documentação do PHP é um processo simples, mas tem um processo ainda assim. Ele pode ser resumido nos seguintes passos:

## Coordenação

As comunicações oficiais ocorrem em *mailing lists* ou por *issues*. Você deve se inscrever e comunicar pelas listas. Inscreva-se no *mailing* e mande um "Olá" para comentar no que está interessado em fazer, ou abra um *issue*. Se preferir pode ficar só observando por um tempo, ou ler os arquivos e *issues* anteriores antes, mas não deixe de conversar com a gente.

### Para autores

Mensagens para a lista de autores devem ser encaminhadas no email [phpdoc@lists.php.net](mailto:phpdoc@lists.php.net).

### Para tradutores

Para se inscrever na lista da tradução para Português do Brasil mande um email em branco para [doc-pt-br-subscribe@lists.php.net](mailto:doc-pt-br-subscribe@lists.php.net). Para conversar basta mandar emails para o endereço [doc-pt-br@lists.php.net](mailto:doc-pt-br@lists.php.net).

### Altere alguns arquivos, envie alguns *pull requests*

Essa é a principal atividade do manual. E a forma de realizar isso é através dos projetos GitHub de cada linguagem do manual. A diferença é que é necessário criar uma conta no GitHub, realizar um *fork* do repositório antes de começar, e enviar *pull requests* quando terminar suas alterações. Veja o [roteiro web](https://github.com/php/doc-pt_br/wiki/Roteiro-web) em caso de dúvidas.

Caso tenha familiaridade com ferramentas em linha de comando, você pode trabalhar no manual através de uma cópia local, conforme explicado no [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git).

**Tradução Português do Brasil:** Esses dois roteiros práticos acima são os que de fato são utilizados pelos tradutores em Português do Brasil. Tenha isso em mente, mas continue lendo o resto deste guia, pois ele contém várias questões de projeto e estilo, que também devem ser seguidos. Depois de terminar de ler esse guia, escolha um dos roteiros acima, para daí dar os primeiros passos práticos na tradução.

## Obtendo acesso direto no repositório oficial

Se você sentir que gosta desse tipo de trabalho, e o está realizando regularmente, existe uma forma mais eficiente que é utilizar o GitHub diretamente. Isso requer uma conta no GitHub e permissões nos repositórios oficiais do PHP. Depois de realizar traduções por alguns meses, converse com os tradutores/autores de como solicitar uma.

Mas esse é o último passo. Primeiro é preciso conseguir alterar o manual. A próxima seção explica como obter os fontes do manual e como eles estão estruturados.

# Estrutura dos fontes do manual

## Baixando os fontes

Os fontes do Manual do PHP estão armazenados em repositórios GitHub. Você não precisa de um acesso especial para realizar o `clone` (cópia local dos arquivos), mas precisará de tal acesso se quiser enviar alterações ao servidor. Esse tutorial assume que você tem um conhecimento básico do git. Caso contrário você a respeito dessa ferramenta com no livro <ins>[Pro Git](https://git-scm.com/book/en/v2).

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

**Tradução Português do Brasil:** Os comandos, completos, para baixar uma cópia funcional da tradução são os seguintes:
```
mkdir phpdoc
cd phpdoc
git clone https://github.com/php/doc-base.git doc-base
git clone https://github.com/php/doc-en.git   en
git clone https://github.com/php/doc-pt_br    pt_BR
```

Estes comandos criarão um diretório chamado `phpdoc`, que você pode mudar para o que desejar. Esse diretório irá conter uma pasta com os fontes em inglês e uma pasta chamada `doc-base`, contendo alguns utilitários.

Caso vá trabalhar exclusivamente com ferramentas online esse passo não é necessário, pois esses arquivos estarão disponíveis nas próprias ferramentas.

A sequência de comandos completa para quem for trabalhar no manual em Português do Brasil está resumida no [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git).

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

Há alguns outros arquivos importantes, não relacionados às extensões.

* `{LANG}/language-defs.ent` - Contém traduções de *entities* utilizados pela linguagem. Por exemplo, os prefixos de capítulos, mas você deve colocar entities utilizados somente por sua linguagem aqui.

* `{LANG}/language-snippets.ent` - Trechos de XML mais longos, traduzidos para a linguagem. Coisas repetitivas como alertas, notas, etc.

* `{LANG}/translation.xml` - Esse arquivo é utilizado para ser um repositório central das traduções, contendo um curto texto introdutório e uma lista de pessoas. Esse arquivo não existe na árvore em Inglês.

## Somente para traduções

Se algum arquivo não existir na sua tradução, o equivalente em Inglês será utilizado na compilação do manual. Isso significa que você *não deve colocar arquivos sem tradução* nos diretórios da tradução. Isso causará confusão na compilação, e poderá fazer com que alguns utilitários parem de funcionar.

Alguns arquivos que existem nos fontes originais não devem ser replicados na tradução. Ou por serem arquivos que só contém dados estruturais, sem texto traduzível (arquivos `/reference/*/entities.*.xml`), ou ainda por serem arquivos gerados automaticamente (por exemplo, `/reference/*/versions.xml`). Para lembrar, só devem ser acrescentados na tradução os arquivos *modificados* por texto traduzido, e não se deve replicar arquivos sem alteração alguma. *Patchs* com arquivos inalterados serão recusados.

# Editando os fontes do manual

Quando for editar os fontes do manual, você tem de lembrar de algumas coisas:

* Utilize somente a codificação UTF-8
* Siga o guia de estilo (abaixo)

## Editando arquivos existentes

Abra os arquivos e altere o texto. Simples assim.

Arquivos em inglês tem uma [tag de revisão](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o) fixa, que não precisa de alteração. Arquivos traduzidos tem uma [tag de revisão e créditos](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o) que precisam ser alterados quando arquivos são sincronizados com o original em inglês.

## Adicionando nova documentação

Para adicionar novos arquivos na documentação original, há algumas opções automatizadas para extensões, explicadas no [PHP Manual Contribution Guide](http://doc.php.net/tutorial/editing.php).

Arquivos inexistentes na tradução mas que existem no original em Inglês, basta copiar o arquivo com o mesmo caminho relativo e nome, dentro de `phpdoc/{LANG}`. O processo de tradução é alterar o conteúdo texto (mas não os atributos) do texto XML. Não se esqueça de preencher ou atualizar a [tag de revisão](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o).

## Validando suas alterações

Cada vez que fizer alterações nos fontes da documentação, seja no Inglês ou numa tradução, você deve validar essas alterações para garantir que o manual esteja compilando sem erros. O script [configure.php](https://github.com/php/doc-base/blob/master/configure.php) contido no repositório [doc-base](https://github.com/php/doc-base) realiza essa validação. O que você deve fazer é executá-lo:

```
cd phpdoc
php doc-base/configure.php --with-lang={LANG}
```

Caso esteja validando os fontes originais você pode omitir a opção `--with-lang`. Quando o processamento acima termina com a mensagem `All good. Saving .manual.xml… done.` então o documento é válido, e você pode então submeter as alterações.

## Enviando suas alterações

Caso tenha que modificar diretamente os repositórios GitHub oficiais, basta fazer o `commit` e `push` se duas alterações.

Caso não possua, as alterações podem ser enviadas por *pull requests*, conforme explicados nos roteiros [git](https://github.com/php/doc-pt_br/wiki/Roteiro-git) e [web](https://github.com/php/doc-pt_br/wiki/Roteiro-web).

Atenção na hora de formular a mensagem que acompanha os commits. É utilizado o seguinte padrão:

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

**Observação**: Esses requisitos já são cumpridos pelas ferramentas online. Se aplicam especificamente para quem faz edições offline.

## Comprimentos de linha

**Fontes em Inglês:** Tente fazer com que as linhas no XML tenham 80 letras ou menos. Esse é um requisito suave, com 100 letras sendo o máximo aceitável. Isto facilita por deixar os *diffs* simples, o que é muito útil aos tradutores de todas as linguas. Então siga essa regra cuidadosamente.

**Fontes traduzidos:** Nas traduções é sugerido um outro estilo. Tente fazer com que o arquivo traduzido tenha o mesmo *número de linhas* que o arquivo original. Em particular, que as linhas contenham quase as mesmas tags, quase nas mesmas linhas, e com a mesma indentação, nem que para isso as linhas traduzidas fiquem bem mais compridas que as linhas do texto original. Isso porque o Inglês é uma língua bem sucinta, de forma que as linhas traduzidas tendem a serem bem maiores. Manter o mesmo número de linhas, e as *tags* quase nas mesmas linhas entre original e tradução ajudam enormemente no processo de *atualização* das traduções, que é a maior parte do esforço.

## *Whitespaces*

No XML faça a indentação do código utilizando um espaço apenas. Não use tabulações. Para exemplos de código PHP utilize quatro espaços para indentação, pois os exemplos devem aderir ao [PEAR Coding Standards](http://pear.php.net/manual/en/standards.php).

## Pontuação

**Fontes em Inglês**: Pontuação no Manual do PHP segue as regras gramaticais anglófonas. Quando escrevendo sentenças sequenciais, como descrições de funções, pontuação normal deve ser utilizada. Listas, títulos, e fragmentos de sentenças não devem ser pontuadas com ponto final. Sentenças não devem ter dois espaços entre si. Vírgulas e apóstrofos devem ser utilizados apropriadamente.

**Fontes em Português**: O mesmo se aplica, porém utilizando as regras do último Acordo Gramatical. Em específico, não é comum em Português que o conectivo *e* seja precedido de vírgula (ao contrário do parágrafo acima, onde foi copiado o estilo em Inglês) e adjetivos e outros qualificativos precedem o substantivo (sendo que o Inglês adota o inverso).

## Personificação

O Manual do PHP é um documento técnico, e assim deve estar escrito. O uso de "você" é comum no manual, o que o deixa com uma aparência pouco profissional. Somente é permitido a personificação em duas seções: o Tutorial e nas FAQs.

**Exemplo incorreto:** `Você pode utilizar o segundo parâmetro opcional para indicar tags que não devem ser eliminadas.`

**Exemplo correto:** `O segundo parâmetro opcional pode ser utilizado para indicar tags que não devem ser eliminadas.`

## Gramática geral

**Fontes em Inglês:** O Manual do PHP deve ser escrito com particular atenção à gramática Inglesa. Contrações devem ser utilizadas apropriadamente. Atenção especial deve ser dedicada à construção de sentenças utilizando preposições (no caso, sentenças não devem se encerrar utilizando preposições).

**Fontes em Português:** A gramática a ser seguida é do último Acordo Ortográfico.

## Termos no Manual do PHP

Vários termos não ingleses, técnicos, são utilizados no corpo do manual, sem uma indicação do estilo apropriado a ser utilizado.

Em Português, alguns termos são traduzidos, alguns não. Termos antigos normalmente utilizados na área não são traduzidos (por exemplo: *string*), enquanto que termos com equivalentes comuns são traduzidos (por exemplo: função, exceção), e termos pouco comuns são mantidos no original mesmo que sejam recentes (*thread*, *prefork*).

Infelizmente não existe uma distinção clara ou vocabulário padronizado do que traduzir ou não, então isso fica por conta da sensibilidade do tradutor. Em último caso, evita-se traduzir os termos quais se espera encontrar numa conversa entre profissionais de informática, em vez da tradução visando um completo iniciante. Por exemplo: *thread* em vez de encadeamento, *trait* em vez de caraterística, e assim por diante.

# Apêndices

O [PHP Manual Contribution Guide](http://doc.php.net/tutorial/) contém uma série de apêndices, com informações pontuais. Replicar aqui os dados específicos é contraproducente. A seguir é dado um resumo dessas informações, mas fica a sugestão de ler o texto original.

O primeiro apêndice é uma [FAQ](http://doc.php.net/tutorial/faq.php), com informações pertinentes sobre como documentar uma nova extensão, commitar ou não texto padrão, o que fazer se o `configure.php` cair por segfault, como fazer links para métodos de classe, como documentar informações de versionamento, links externos, formatação de notas, documentação de parâmetros opcionais, como lidar com texto repetitivo, e como configurar o git.

Essas são questões mais pertinentes aos autores do manual. De pertinente à tradução é a FAQ **Do I need to edit these entities&ast; files?**. A resposta é não. Arquivos cujo conteúdo é apenas uma lista de *entities* XML são gerados automaticamente, e não devem ser traduzidos. Mesmo que tal arquivo seja editado manualmente no original (ou seja, está adicionado no git) ele não deve ser replicado na tradução.

O segundo apêndice contém detalhes do processo de [compilação do manual](http://doc.php.net/tutorial/builds.php). Horários de sincronização entre espelhos, nomes das máquinas e seus responsáveis, quais linguagens são compiladas ou estão desativadas e afins.

O terceiro apêndice é bem interessante, e merece uma leitura: [Porque nós nos importamos com espaços invisíveis](http://doc.php.net/tutorial/whitespace.php). Esse é um padrão que é seguido à risca nos originais, mas que infelizmente nas traduções o negócio é bem mais relaxado. Vale a pena conhecer, e mais, praticar, como uma forma de gerar *diffs bonitos*, e assim ser mais *respeitado* nas comunidades open source.

O [penúltimo apêndice](http://doc.php.net/tutorial/user-notes.php) é um guia de como lidar com as notas de usuário, sua moderação e/ou inclusão no manual. Caso já tenha uma credencial PHP.net, a moderação das notas de usuário é um trabalho sem fim, assim como a própria tradução do manual, e toda ajuda é bem vinda.

O [último apêndice](http://doc.php.net/tutorial/local-setup.php) ensina como levantar um ambiente de compilação e visualização da documentação, ou seja, como recriar os manuais a partir dos fontes, e como criar um espelho da documentação. Mais interessante para quem quer ver o resultado final das traduções, ou para quem está trabalhando especificamente alterações na parte visual do manual.