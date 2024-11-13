# Introdução

O PHP é bem conhecido por possuir uma excelente documentação. Documentação esta que é criada por voluntários que fazem alterações coletivamente, todos os dias.

Esse guia é um resumo do guia original em inglês, *PHP Manual Contribution Guide*, disponível em [http://doc.php.net/tutorial/](http://doc.php.net/tutorial/). A leitura do guia original é importante para todos aqueles que desejem se tornar tradutores oficiais do manual, e para além disso, de se tornarem autores ou editores do manual.

Porém o guia original é longo e extenso, e aqui resumimos ao máximo as informações, em português, para permitir um começo bem mais suave aos novos participantes. Esse guia resumido facilita também a vida dos tradutores atuais, ao concentrar comandos de ferramentas e convenções utilizadas na tradução brasileira, onde elas diferem das convenções oficiais, em um único documento.

## Estrutura da documentação

O Manual do PHP é escrito em arquivos XML seguindo o padrão DocBook. Cada língua do manual é hospedada em repositórios GitHub separados. O manual em inglês fornece a estrutura básica, e as traduções vão lentamente incluindo arquivos em seus próprios repositórios.

Um processo de compilação especial compila uma versão da tradução que usa os arquivos traduzidos, e complementa os arquivos faltantes com a versão do manual em inglês.

### O manual em inglês

Os fontes do manual em inglês estão hospedados no repositório [`php/doc-en`](https://github.com/php/doc-en) no GitHub, e a coordenação desse manual ocorre através da maillist [phpdoc@lists.php.net](mailto:phpdoc@lists.php.net), e também através de *issues* e *pull requests* no repositório GitHub.

### O manual em português do Brasil

Os fontes do manual em inglês estão hospedados no no reposiório [`php/doc-pt_br`](https://github.com/php/doc-pt_br) no GitHub, e a coordenação desse manual ocorre através da maillist [phpdoc@lists.php.net](mailto:doc-pt-br@lists.php.net) e também através de *issues* e *pull requests* no repositório GitHub da tradução.

Para se inscrever na listas dos originais e da tradução, envie um email para [doc-pt-br-subscribe@lists.php.net](mailto:doc-pt-br-subscribe@lists.php.net) e [phpdoc@lists.php.net](mailto:doc-pt-br@lists.php.net), respectivamente. E para acompanhar os repositórios, inscreva-se através da funcionalidade de `Watch` dos repositórios.

Para além dos repositórios de fontes XML, há também o repositório [`php/doc-base`](https://github.com/php/doc-base), que contém o ferramental de validação e compilação do manual. Apesar dele ser uma parte importante do Manual do PHP em todas as linguagens, provavelmente somente os coordenadores das traduções acompanham esse repositório, não sendo parte do dia a dia de autores, editores e tradutores.

## Estrutura de uma tradução

O processo de tradução ocorre através da replicação de cada arquivo dos originais em inglẽs, em um arquivo já traduzido no repositório da tradução. Há também um grande trabalho contínuo de atualizações, recriando nas traduções as alterações realizadas nos originais em inglês.

É possível fazer as traduções e atualizações utilizando apenas a interface web do GitHub, mas isso provavelmente só vai funcionar para alterações pontuais. Para fazer traduções de arquivos inteiros, é mais viável fazer cópias dos repositórios e trabalhar com arquivos locais.

O passo a passo de usar a interface web é explicado em um [roteiro específico](https://github.com/php/doc-pt_br/wiki/Roteiro-web). Mas nesse guia estamos focados em traduções completas, e daí vamos utilizar um resumo do [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git).

## Baixando os fontes

Os arquivos fontes do manual e  ferramentas associadas estão publicados em repositórios GitHub, de forma que você não precisa de um acesso especial para realizar uma cópia dos dados. Esse tutorial assume que você tem um conhecimento básico do `git`. Caso contrário você pode aprender a respeito dessa ferramenta com no livro [Pro Git](https://git-scm.com/book/en/v2). Há também um guia prático e extremamente resumido disponível em [rogerdudler.github.io](https://rogerdudler.github.io/git-guide/index.pt_BR.html).

Para baixar os arquivos do manual, utilize os seguintes comandos:

```
mkdir phpdoc
cd phpdoc

git clone https://github.com/php/doc-base.git doc-base
git clone https://github.com/php/doc-en.git   en
git clone https://github.com/php/doc-pt_br    pt_BR
```

Estes comandos criarão um diretório chamado `phpdoc`, que você pode mudar o nome se deseja. Esse diretório irá conter diretórios com os fontes em inglês em `en`, os fontes em português em `pt_BR`, e as ferramentas de tradução no diretório `doc-base`.

A sequência de comandos completa para quem for trabalhar no manual em Português do Brasil está resumida no [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git).

## Arquivos traduzir e especiais

A imensa maioria dos arquivos dentro dos diretórios de fontes do manual são arquivos XML simples, que devem ser traduzidos os textos mas não as tags e atributos XML.

Há alguns arquivos mais importantes ou com funções diferentes:

* `translation.xml` - Esse arquivo é utilizado como um repositório central de informações dos tradutores, podendo ser utilizado também para coordenação. Contém um texto introdutório e uma lista dos tradutores. Esse arquivo não existe na árvore em Inglês;

* `language-defs.ent` - Contém traduções de *entities* utilizados pela linguagem, que aparecem copiados em várias partes do manual;

* `language-snippets.ent` - *Entities* XML mais longos, traduzidos para a linguagem. Coisas repetitivas como alertas, notas, etc.


Se algum arquivo não existir em uma tradução, o equivalente em inglês será utilizado na compilação do manual. Isso significa que você *não* deve colocar arquivos *sem tradução* nos diretórios da tradução. Isso causará confusão na compilação, e poderá fazer com que a compilação do manual pare de funcionar.

Alguns arquivos que existem nos fontes originais não devem ser replicados na tradução se não tiverem texto nenhum. São arquivos que só contém dados estruturais, sem texto traduzível, ou ainda por serem arquivos gerados automaticamente. Em resumo, só copie arquivos em que alguma tradução seja feita, e *não* replique arquivos sem tradução alguma.

Para ver exemplos desses arquivos "não traduzir e não copiar", veja o conteúdo de arquivos com nomes `reference/*/entities.*.xml` ou `reference/*/versions.xml` no repositório de fontes em inglês.

## Editando os fontes do manual

Os fontes do manual seguem uma padronização específica para arquivos texto, a saber:

* Somente codificação UTF-8;
* Somente fim de linhas `\n`;
* Indentação somente espaços;
* Espaços a direita removidos.

O texto em si segue um guia de estilo, descrito mais abaixo.

## Rastreamento de versões

Arquivos em inglês podem conter uma tag de revisão fixa, na forma de um comentário XML assim: `<!-- $Revision$ -->`. Já os arquivos traduzidos devem conter [tag de revisão e créditos](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o), que precisam ser alterados toda vez que um arquivo é atualizado.

## Validando suas alterações

Cada vez que fizer alterações nos fontes da documentação, seja no Inglês ou numa tradução, você deve validar essas alterações para garantir que o manual esteja compilado sem erros. O script [configure.php](https://github.com/php/doc-base/blob/master/configure.php) contido no repositório [doc-base](https://github.com/php/doc-base) realiza essa validação. O que você deve fazer é:

* Para validar o manual em inglês:
```
php doc-base/configure.php
```
* Para validar o manual em português brasileiro:

```
php doc-base/configure.php --with-lang=pt_BR
```

Caso esteja validando os fontes originais você pode omitir a opção `--with-lang`. Quando o processamento acima termina com a mensagem `All good. Saving .manual.xml… done.` então o documento é válido, e você pode então submeter as alterações.

## Enviando suas alterações

O envio de alterações segue o fluxo normal do controle de versão git. Primeiro você executa os comandos `git add` e `git commit` no seu repositório local, e depois executa um `git push` contra repositório um central público.

Atenção na hora de formular a mensagem que acompanha os commits. É utilizado o seguinte padrão:

```
Um breve resumo de uma linha, na primeira linha

Um bloco de texto, opcional, contendo a descrição detalhada
das alterações realizadas, separado do resumo com uma linha
em branco, e podendo utilizar formatação Markdown simples,
com linhas limitadas a 70 caracteres ou menos.

Linha final de comandos automáticos.
```

A linha final reconhece comandos automatizados no formato:

* `Closes GH-nnn` -- Automaticamente fecha um *issue* no GitHub associado.
* `Fix #nnnnn: Bug title` -- Automaticamente fecha o respectivo bug no [bugtracker](https://bugs.php.net/);

Os tradutores têm acesso para fazer `pull`s diretamente contra os repositórios oficiais. Para contribuições de pessoas sem acesso direto, após o `git pull` acima, é necessário iniciar um `pull request` na interface do GitHub, a partir do seu repositório fork.

## Visualizando as alterações online

A documentação é compilada diariamente às 23:00 CST, e então sincronizada em vários sites espelho. Um site espelho especial está disponível no link [docs.php.net](http://docs.php.net/), onde a compilação do manual é atualizada a cada seis horas. Se algum erro ocorrer, a mensagem é encaminhada para a lista apropriada (`doc-$LANG@lists.php.net`). Os logs das compilações estão disponíveis no endereço [http://doc.php.net/logs/](http://doc.php.net/logs/).

# Guia de estilo

## Requisitos técnicos

* Todos os arquivos devem estar codificados em UTF-8 sem BOM;
* Utilizar somente fins de linha estilo Unix (`\n`);
* Indentação com espaços;
* Espaços à direita removidos.

## Comprimentos de linha

### Manual em inglês

Mantenha as linhas dos arquivos XML em comprimentos em até 80 caracteres, mais ou menos. Também é recomendado começar novas sentenças em novas linhas, mesmo dentro de um parágrafo (também conhecido como [quebras de linha semânticas](https://sembr.org/)).

### Tradução brasileira

Na tradução brasileira é sugerido um outro estilo. Tente fazer com que o arquivo traduzido tenha o mesmo *número de linhas* que o arquivo original.

Em particular, que as linhas contenham quase as mesmas tags, quase nas mesmas linhas, e com a mesma indentação, nem que para isso as linhas traduzidas fiquem bem mais compridas que as linhas do texto original.

Isso porque o Inglês é uma língua bem sucinta, de forma que as linhas traduzidas tendem a serem bem maiores. Manter o mesmo número de linhas, e as *tags* quase nas mesmas linhas entre original e tradução ajudam enormemente no processo de *atualização* das traduções, que é a maior parte do esforço.

## *Whitespaces*

O XML é identado com um espaço. Não use tabulações. Para exemplos em código PHP, utilize os padrões específicos para [exemplos no manual](https://doc.php.net/guide/cs-for-examples).

<!-- alfsb: parei aqui. Agora reler o novo dochowto -->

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





## Obtendo acesso direto no repositório oficial

Se você sentir que gosta desse tipo de trabalho, e o está realizando regularmente, existe uma forma mais eficiente que é utilizar o GitHub diretamente. Isso requer uma conta no GitHub e permissões nos repositórios oficiais do PHP. Depois de realizar traduções por alguns meses, converse com os tradutores/autores de como solicitar uma.

Mas esse é o último passo. Primeiro é preciso conseguir alterar o manual. A próxima seção explica como obter os fontes do manual e como eles estão estruturados.