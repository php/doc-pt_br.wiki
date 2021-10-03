**Atenção:** Esse arquivo está desatualizado por conta do descomissionamento dos repositório Git no php.net. Veja o Guia do acesso direto enquanto isso.


# Para Autores e Tradutores

Os autores e tradutores oficiais, que possuam credencial PHP.net podem realizar os procedimentos diretamente contra os repositórios oficias. Segue uma pequena compilação de procedimentos para esse grupo.

1. A autenticação com o repositório git oficial se dá inteiramente por conexões criptografadas. Você deve depositar sua chave SSH pública (arquivo `id_rsa.pub`) em seu perfil no sistema [master.php.net](https://master.php.net/manage/users.php).

2. O clone deve ser realizado diretamente pelo protocolo nativo git, deixando a opção do acesso por `https://` somente se necessário:

```
mkdir phpdoc
cd phpdoc
git clone git@git.php.net:/doc/base.git   doc-base
git clone git@git.php.net:/doc/en.git     en
git clone git@git.php.net:/doc/pt_br.git  pt_BR
```

3. O desenvolvimento da documentação ocorre basicamente no `master/main/HEAD`, de forma que um simples `git push` é suficiente para publicar as atualizações, embora isso possa ocasionalmente esbarrar em conflitos que então necessitem de merges e rebases mais complicados. Nada impede que você trabalhe em *branchs* no ambiente local, *branchs* esses abandonados logo após um `push`. Mas aí fica a solicitação de squashar os commits locais, realizando pushs mais atômicos.

# Aplicação de pull requests

A aplicação de pull requests envolve um ambiente local sem alterações. Fica a sugestão de ter um checkout separado só para realizar esse tipo de serviço:

```
mkdir phpdoc-prs
cd phpdoc-prs
git clone git@git.php.net:/doc/base.git   doc-base
git clone git@git.php.net:/doc/en.git     en
git clone git@git.php.net:/doc/pt_br.git  pt_BR
```

O workflow seguinte, utilizando os utilitários abaixo, cobre todo o fluxo.

1. Primeiro deve-se atualizar e conferir se o repositório oficial está compilando corretamente: `./conf.sh`.

2. Em caso de problemas de IDs inexistentes, o `find.sh` pode ajudar a procurar em todos os checkouts, assim como o `open.sh` ajuda a partir de um único caminho abrir o par de arquivos envolvidos na correção.

3. Com tudo funcionando, deve-se baixar e aplicar o patch com o `./test.sh [pr-number] [pr-author]`. Esse script prepara também a mensagem de commit e testa a compilação do manual após a aplicação do patch.

4. Tudo perfeitamente funcionando, hora de enviar as alterações para o repositório oficial com um `./push.sh`. A própria mensagem de commit lida com o fechamento do *pull request* no GitHub.

Esses comandos vão abrir o texto da mensagem para edição, utilizando o editor padrão, normalmente o `vim`. Se você nunca ouviu falar do [Vim](https://www.vim.org/), fica a sugestão de executar o comando a seguir para alterar para um editor mais simples:

```
git config --global core.editor "nano"
```

E é isso.

### `conf.sh`

```
(cd doc-base; git pull)
(cd en;       git pull)
(cd pt_BR;    git pull)

php doc-base/configure.php --with-lang=pt_BR --enable-xml-details
php doc-base/scripts/revcheck.php pt_BR > revcheck.html
xdg-open revcheck.html

(cd pt_BR; git status)
```

**Observação:** As linhas que referenciam `revcheck.html` podem ser comentadas.

### `find.sh`
```
grep -ri --exclude-dir={doc-base,.svn} --color $1 .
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
gedit > /dev/null 2>&1 &
gedit $en $br
```

### `test.sh`
```

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 [pr number] [pr author]" >&2
    exit 1
fi

rm patch.txt
wget "https://patch-diff.githubusercontent.com/raw/php/doc-pt_br/pull/$1.patch" -O patch.txt
(cd pt_BR; git apply ../patch.txt 2>&1 | tee ../merge.txt)

php doc-base/configure.php --with-lang=pt_BR --enable-xml-details
(cd pt_BR; git status)
(cd pt_BR; git diff)

echo "# Check the message bellow. Delete the dot line bellow to make a change." > messg.txt
echo "."                                                                        >> messg.txt
echo "Translations by @$2 - https://github.com/phpdocbrbridge/traducao/pull/$1" >> messg.txt
echo ""                                                                         >> messg.txt
echo "Closes GH-$1."                                                            >> messg.txt

echo "If OK, then:"
echo "    ./push.sh"
echo
```

### `push.sh`
```
cd pt_BR
git commit -a --template ../messg.txt
git push
```