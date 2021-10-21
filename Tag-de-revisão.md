### Teoria e prática da tag de revisão

> Esse é um extrato do [guia geral](https://github.com/php/doc-pt_br/wiki/Roteiro-Git#passo-2-traduzir-ou-atualizar-um-arquivo) de tradução, destacado apenas para facilitar mais rapidamente a informação. Não altere esse arquivo.

Para facilitar a sincronização entes fontes originais e traduções há uma linha especial nos arquivos, chamada *revision tag* (tag de revisão). Em cada tradução ou atualização essa tag de revisão precisa ser sincronizada, conforme o explicado a seguir.

Nos arquivos **originais** podem conter uma linha bem no começo do arquivo, com o seguinte formato:

```
<!-- $Revision: ...
```

Nos **arquivos traduzidos** essa linha deve ser **substituída** por uma linha no formato:

```
<!-- EN-Revision: hhhh Maintainer: xxxx Status: ssss --><!-- CREDITS: zzzz,yyyy,xxxx -->
```

Onde:

* `hhhh`: É o hash **completo** que aparece no `revcheck`.
* `xxxx`: É o login do tradutor que mexeu por último no arquivo, ou seja, você. Caso possua uma credencial PHP.net é o seu login puro (sem arroba), caso não possua uma credencial então informe aqui`@seu.login.github` (incluindo o arroba).
* `ssss`: É um código de status, conforme abaixo.
* `zzzz,yyyy,xxxx`: Uma relação de todas as pessoas que trabalharam no arquivo, incluindo você. Logins separados por vírgula.

Os valores previstos para o Status são:

* `ready`: Significa que a tradução está pronta.
* `rev`: Significa que a tradução está pronta, mas que o tradutor solicita que outra pessoa revise.
* `wip`: Sigla de *work in progress*, uma tradução que está no meio do caminho. Entre em contato *maintainer* do arquivo ou discuta a situação na lista, caso encontre um arquivo ainda `wip` depois de muito tempo.

Basicamente o que você faz é atualizar o texto traduzido, sincronizar o hash da tradução a partir do hash informado no `revcheck.php`, acrescentar seu login na lista `CREDITS:`.

Você pode também preencher seu login em `Maintainer:`, caso queira puxar para si a responsabilidade de manter o arquivo atualizado. Tome o cuidado de verificar se o nome do `Maintainer` anterior está na lista de `CREDITS`, e se não tiver, acrescente-o também, antes do seu.

Pode ocorrer do arquivo original não conter uma linha com `<!-- $Revision:$ -->`. Nesses casos, as tags `EN-Revision` e `CREDITS:` devem ser colocas ao final da primeira linha.

**Observação:** Os scripts de monitoração das traduções utilizam expressões regulares bem simples para ler a tag de revisão, então os espaços, ordem e formato geral das tags precisam ser exatamente como nos exemplos acima. De outra forma o script não rastreia corretamente as traduções.