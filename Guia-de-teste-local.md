Os autores e tradutores oficiais, que possuam privilégios de escrita nos repositórios GitHub oficiais podem realizar os procedimentos diretamente contra os repositórios. Segue uma compilação de procedimentos para esse grupo.

1. A autenticação com os repositórios GitHub oficiais se dá inteiramente por conexões criptografadas. Você deve depositar [sua chave SSH pública](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key) (na forma do arquivo `id_rsa.pub`) em [seu perfil no GitHub](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

2. O clone deve ser realizado diretamente pelo protocolo nativo git, deixando a opção do acesso por `https://` somente se necessário:

```
mkdir phpdoc
cd phpdoc
git clone git@github.com:php/doc-base.git   doc-base
git clone git@github.com:php/doc-en.git     en
git clone git@github.com:php/doc-pt_br.git  pt_BR
```

3. O desenvolvimento da documentação ocorre basicamente no ramo principal, de forma que um simples `git push` é suficiente para publicar as atualizações. Nada impede que você trabalhe em branchs no ambiente local, branchs esses abandonados logo após um `push`. Mas aí fica a solicitação de squashar os commits locais, realizando pushs mais atômicos.

# Teste pull requests

Antes da aplicação de pull requests, é necessários testados em ambiente local, sem outras alterações. Fica a sugestão de ter um checkout local, em separado, só para realizar esse tipo de serviço:

```
mkdir phpdoc-test-pulls
cd phpdoc-test-pulls
git clone git@github.com:php/doc-base.git   doc-base
git clone git@github.com:php/doc-en.git     en
git clone git@github.com:php/doc-pt_br.git  pt_BR
```

O workflow seguinte, utilizando os utilitários abaixo, que cobrem todo o fluxo.

1. Primeiro deve-se atualizar e conferir se o repositório oficial está compilando corretamente: `./conf.sh`.

2. Em caso de problemas de IDs inexistentes, o `find.sh` pode ajudar a procurar textos em todos os diretórios, original e traduções, assim como o `open.sh` ajuda a abrir original e tradução simultaneamente a partir de um único caminho relativo.

3. Com o `./conf.sh` passando sem problemas, deve-se baixar e aplicar o patch com o `./test.sh [pr-number]`. Esse script prepara também a mensagem de commit e testa a compilação do manual após a aplicação do patch.

4. Com tudo perfeitamente funcionando, hora de enviar as alterações. Realize o merge diretamente pela interface do GitHub e após isso rode um `./wipe.sh` para restabelecer o repositório de testes ao seu estado original.

Alternativamente, se você precisar realizar uma alteração diretamente, sem passar por um pull request, pode realizar as alterações e então realizar o push diretamente. O `push.sh` abaixo ilustra esse processo.

Os comandos de `commit` vão abrir um editor de texto para edição da mensagem do commit, utilizando o editor padrão de texto do seu sistema operacional, normalmente o `vim`. Se você nunca ouviu falar do [Vim](https://www.vim.org/), fica a sugestão de executar o comando a seguir para alterar para um editor mais simples:

```
git config --global core.editor "nano"
```

O fluxo, em grande resumo:

1. `./conf.sh`
2. `./test.sh [pr-number]`
3. `./wipe.sh`
4. Merge diretamente no GitHub

E é isso.

**Atenção:** O `wipe.sh` é extremamente agressivo. Ele descartará quaisquer alterações locais, para criar ou recriar um ambiente mais próximo do repositório no servidor.

### `conf.sh`

```
(cd doc-base; git pull)
(cd en;       git pull)
(cd pt_BR;    git pull)

#php doc-base/scripts/revcheck.php pt_BR > revcheck.html
#xdg-open revcheck.html

php doc-base/configure.php --with-lang=pt_BR --enable-xml-details

(cd pt_BR; git status)
```

**Observação:** As linhas comentadas permitem a criação e exibição automática do `revcheck.html` em cada execução. Multo útil caso estejam trabalhando em uma estação desktop com interface gráfica.

### `find.sh`
```
grep -ri --exclude-dir={doc-base,.svn,.git} --color "$1" .
```

### `open.sh`
```
#!/bin/bash

linha=$1

linha=${linha/'phpdoc/'/''}
linha=${linha/'/trunk/'/'/'}
linha=${linha/'./'/''}
linha=${linha/'en/'/''}
linha=${linha/'pt_BR/'/''}

en="en/${linha}";
br="pt_BR/${linha}";

#echo $en;
#echo $br;

nohup gedit $en $br > /dev/null 2>&1 &
#atom $en $br
```

### `test.sh`
```
#!/bin/bash

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 [pr number]" >&2
    exit 1
fi

#source wipe.sh

rm patch.txt
wget "https://patch-diff.githubusercontent.com/raw/php/doc-pt_br/pull/$1.diff" -O patch.txt


if ! $(cd pt_BR; git apply --check ../patch.txt); then

    #(cd pt_BR; git apply --verbose --reject ../patch.txt;)
    (cd pt_BR; git apply --verbose ../patch.txt;)

else

    (cd pt_BR; git apply ../patch.txt 2>&1 | tee ../merge.txt;)
    php doc-base/configure.php --with-lang=pt_BR --enable-xml-details    
    (cd pt_BR; git status)
    (cd pt_BR; git diff)

    echo
    echo "If OK, accept the pull on GitHub and then "
    echo "    ./wipe.sh"
    echo ""

fi
```

### `push.sh`
```
if [ $# -eq 0 ]
then msg='Update translation.';
else msg=$1;
fi

(cd pt_BR; git commit -a -m "\"$msg\"")
(cd pt_BR; git push)
(cd pt_BR; git status)
```


### `wipe.sh`
```
(cd pt_BR; git clean -f -d)
(cd pt_BR; git checkout .)

(cd pt_BR; git reset  --hard )
(cd pt_BR; git pull --rebase )
(cd pt_BR; git rebase --skip )

(cd doc-base; git pull)
(cd en;       git pull)
(cd pt_BR;    git pull)

(cd pt_BR; git status)
```