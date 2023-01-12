## Por onde começar

Olá, e seja bem vindo!

Caso tenha encontrado algum problema na tradução, ou um arquivo desatualizado, você pode realizar alterações diretamente do seu navegador através de um *fork* e *pull requests* (ver [roteiro web](https://github.com/php/doc-pt_br/wiki/Roteiro-web)) ou através de um *clone* local (ver [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git))

Para participar mais ativamente, da mesma forma que os tradutores oficiais, há o longo e detalhado [Guia de edição do manual](https://github.com/php/doc-pt_br/wiki/Guia-de-edi%C3%A7%C3%A3o-do-manual).

As discussões ocorrem via *issues* aqui ou através da [lista de discussão oficial](https://github.com/php/doc-pt_br/wiki/Guia-de-edi%C3%A7%C3%A3o-do-manual#entrando-para-a-equipe).

Os arquivos desatualizados são prioridade, e podem ser conferidos na [Situação atual](https://github.com/php/doc-pt_br/wiki/Situa%C3%A7%C3%A3o-atual). Ao traduzir um arquivo, é importante também atualizar a [Tag de revisão](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o).

## Roteiros de tradução

Há várias maneiras de contribuir com o manual, a saber.

* Realizar traduções diretamente pelo seu navegador. Veja o [roteiro web](https://github.com/php/doc-pt_br/wiki/Roteiro-web) para mais detalhes;

* Realizar traduções a partir arquivos baixados localmente, com mais ferramentas (permite realizar a compilação do manual, detectar erros e gerar estatísticas). Veja o [roteiro git](https://github.com/php/doc-pt_br/wiki/Roteiro-git).

* Há também a tradução do [Guia de edição do manual](https://github.com/php/doc-pt_br/wiki/Guia-de-edi%C3%A7%C3%A3o-do-manual). Esse manual, bem mais longo, contém os procedimentos e detalhes para editores e tradutores do manual, para além dos procedimentos puramente técnicos do roteiro git.

Estas opções estão listadas em ordem de facilidade. A primeira opção permite realizar traduções direto do navegador mas não fornece ferramental de verificação. As últimas opções, que utilizam linha de comando, exigem maior conhecimento e instalação de ambiente, sendo mais facilmente montado e mantido em ambientes Linux. Apesar da complicação a mais, é o necessário para trabalhar ma tradução com maior frequência.

As primeiras opções permitem participar da tradução sem acesso à organização do PHP. O procedimento para conseguir o acesso, aliás, é começar a traduzir sem uma credencial, enviando *patchs* ou *pull requests* através deste projeto. As credenciais podem ser solicitadas depois de alguns meses de envios contínuos.

## Resumo

Pequenas correções e ajustes usando GitHub:

1. Faça um fork do projeto [php/doc-pt_br](https://github.com/php/doc-pt_br);
2. Altere o arquivo no seu fork, diretamente pelo navegador;
3. Faça um [pull request](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) dessas alterações.

Ou para trabalhar com arquivos locais:

Setup inicial:

```
# Seu nome de usuário aqui:
GU="seu_user_github_aqui"

mkdir phpdoc
cd phpdoc
git clone git@github.com:php/doc-base.git   doc-base
git clone git@github.com:php/doc-en.git     en
git clone git@github.com:$GU/doc-pt_br.git  pt_BR

cd pt_BR
git remote add upstream git@github.com:php/doc-pt_br.git
cd ..
```

Toda vez que iniciar ou terminar uma tradução:

```
(cd pt_BR;    git fetch upstream)

(cd doc-base; git pull)
(cd en;       git pull)
(cd pt_BR;    git pull)

php doc-base/scripts/revcheck.php pt_BR > revcheck.html
xdg-open revcheck.html

php doc-base/configure.php --with-lang=pt_BR --enable-xml-details

(cd pt_BR; git status)
```

## Em vídeo!

TODO