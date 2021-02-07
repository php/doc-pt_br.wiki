O manual do PHP apresenta uma grande quantidade de arquivos desatualizados, e uma quantidade ainda maior de arquivos não traduzidos. A seguir o que pode ser feito para melhorar essa situação:

### Up to date files

São os arquivos atualizados com a árvore `en`. Os arquivos que entram para esse grupo são aqueles que possuam na tag de acompanhamento com hash sincronizado, ou seja, são os arquivos que não precisam de interferência para além de uma revisão geral.

### Outdated Files - [Lista de arquivos](http://doc.php.net/revcheck.php?p=files&lang=pt_BR)

São os arquivos que estão desatualizados (com hash diferente entre originai e tradução) e que portanto precisam de atenção imediata.

Aqui é preciso realizar um diff entre versões do original (para saber o que mudou) e de aplicar essas alterações na tradução. É necessário também atualizar a tag de revisão.

### Files without revision number - [Lista de arquivos](http://doc.php.net/revcheck.php?p=misstags&lang=pt_BR)

Os arquivos nesta categoria não possuem tag de revisão para fazer o acompanhamento, sendo assim, não existe a possibilidade de acompanhar se os arquivos estão, ou não, atualizados.

Este problema foi introduzido na migração, em 2009, do CSV para SVN.

Aqui é necessário fazer uma leitura linha a linha entre original e tradução, caçando eventuais diferenças, ou de se adotar uma solução mais drástica, de descartar a tradução em pró de uma tradução nova. Mesmo nesses casos, lembre-se de preservar os nomes dos tradutores anteriores na tag `CREDITS`.

### Files available for translation - [Lista de arquivos](http://doc.php.net/revcheck.php?p=missfiles&lang=pt_BR)

Arquivos disponíveis para tradução. Estes jamais foram traduzidos e representam grande parcela dos arquivos que precisam de atenção.

### Revcheck local

Para obter uma lista atualizada dessas estatísticas, a partir do seu checkout local, execute:

```
wget -O revcheck.php https://raw.githubusercontent.com/alfsb/phpdoc/main/revcheck.php
php revcheck.php pt_BR > revcheck.html
xdg-open revcheck.html 
```

Isso irá criar um arquivo local chamado `revcheck.html` com as mesmas estatísticas, além de um sumário das reservas de arquivos conforme descrito no arquivo `translation.xml`.