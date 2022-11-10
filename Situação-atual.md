O manual do PHP possui uma grande quantidade de arquivos desatualizados, e uma quantidade ainda maior de arquivos não traduzidos. A seguir o que pode ser feito para melhorar essa situação.

### Arquivos desatualizados (*Outdated Files*) - [Lista](http://doc.php.net/revcheck.php?p=files&lang=pt_br)

São os arquivos que estão dessincronizados (com hash diferente entre originai e tradução) e que portanto precisam de atenção imediata.

Aqui é preciso realizar um diff entre versões do original para saber o que mudou, e de aplicar essas alterações na tradução. É necessário também atualizar a tag de revisão.

Você pode ver a lista de arquivos desatualizados, assim como link que gera o diff automaticamente [aqui](http://doc.php.net/revcheck.php?p=files&lang=pt_br).

### Arquivos sem revtag (*Missing revision, Files without EN-Revision*) - [Lista](http://doc.php.net/revcheck.php?p=misstags&lang=pt_br)

Os arquivos nesta categoria não possuem tag de revisão que permite o acompanhamento, sendo assim, esses arquivos provavelmente estão muito desatualizados.

Este problema foi introduzido na migração, em 2009, do CSV para SVN.

Aqui é necessário fazer uma leitura linha a linha entre original e tradução, caçando eventuais diferenças, ou de se adotar uma solução mais drástica, de descartar a tradução anterior e fazer uma tradução nova. Mesmo nesses casos, lembre-se de preservar os nomes dos tradutores anteriores na tag `CREDITS`.

Ver lista de arquivos sem revtag [aqui](http://doc.php.net/revcheck.php?p=misstags&lang=pt_br).

### Arquivos não traduzidos (*Untranslated files*) - [Lista](http://doc.php.net/revcheck.php?p=missfiles&lang=pt_br).

Arquivos disponíveis para tradução. Aqui o procedimento é criar um arquivo, na tradução, com o mesmo caminho do arquivo original, e realizar a tradução com a criação da tag de revisão.

Ver lista de aquivos não traduzidos [aqui](http://doc.php.net/revcheck.php?p=missfiles&lang=pt_br).

### Revcheck local

Para obter uma lista atualizada dessas estatísticas, a partir do seu checkout local, execute:

```
php doc-base/scripts/revcheck.php pt_BR > revcheck.html
xdg-open revcheck.html
```