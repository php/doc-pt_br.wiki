### Cadastro ou login no Github

Para iniciar com sua contribuição ao manual utilizando a interface web do GitHub, basta seguir esses passos.

As funcionalidades ocorrem dentro de uma conta do GitHub. Faça o [login](https://github.com/login) ou [cadastre-se](https://github.com/join).

### Fork no projeto de tradução

Vá até a [página inicial da tradução](https://github.com/php/doc-pt_br) e clique em [`Fork`](https://github.com/php/doc-pt_br/fork), acima e à direita da página. Isso irá criar uma cópia do repositório sob seu usuário, e sob seu controle.

![image](https://user-images.githubusercontent.com/10078152/212372298-ce61286d-45ea-4f15-b155-4eb45f518ce2.png)

### Editar os arquivos

Localize o arquivo que deseja alterar a partir da [página de códigos fonte](https://github.com/php/doc-pt_br), clique no nome do arquivo, e na nova página clique no botão de alterar (com ícone de um lápis inclinado).

![image](https://user-images.githubusercontent.com/10078152/212372915-2845ebc1-8e93-4481-98af-8249dc92d7cb.png)

Caso esteja editando o arquivo a partir da listagem de [arquivos desatualizados](http://doc.php.net/revcheck.php?p=files&lang=pt_br), é importante alterar a [tag de revisão](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o) e preencher o campo `EN-Revision:` com o hash do arquivo em inglês dessa listagem.

### Arquivos não traduzidos

No GitHub da tradução existem só os arquivos já traduzidos. Para acrescentar um novo arquivo, basta clicar em `Add file` > `Create new file`. Será aberta uma tela para informar o caminho completo e o nome do novo arquivo, que deve ser idêntico ao arquivo original.

Para criar um arquivo dentro de um diretório novo, basta informar o caminho completo do arquivo, com os nomes de diretórios separados por barra normal (`/`), que a interface fará a criação de diretórios automaticamente.

Quanto terminar as alterações não se esqueça de criar ou editar a [tag de revisão](https://github.com/php/doc-pt_br/wiki/Tag-de-revis%C3%A3o) e salvar suas alterações!

![image](https://user-images.githubusercontent.com/10078152/212373761-18e78997-18e8-4a46-83b6-80e9711a6e24.png)

### Enviar modificações

Assim que terminar, envie suas alterações para revisão:

1. Navegue até a página `Code` de seu *fork*, e clique em `Contribute` e depois em `Open pull request`.

![image](https://user-images.githubusercontent.com/10078152/212375400-aba7b00d-f68d-48bf-b5ae-31febbd921d3.png)

Na nova página, revise o conjunto de alterações abaixo, e caso esteja satisfeito clique em `Create pull request`.

![image](https://user-images.githubusercontent.com/10078152/212375627-c372b9dd-a6ce-4014-a607-a7752942c008.png)

Pronto. Suas alterações foram encaminhadas ao repositório oficial. Você pode acompanhar a aplicação dos seus *pull requests* através da página [https://github.com/php/doc-pt_br/pulls](https://github.com/php/doc-pt_br/pulls).

O que fazer agora? Agora é esperar a discussão e eventual aprovação do seu PR. Enquanto isso estude as [Prioridades](https://github.com/php/doc-pt_br/wiki/Prioridades) para planejar sua próxima contribuição!

### Depois que o seu *pull request* é aceito

Após o *merge* do *pull request* no repositório oficial, o seu *fork* ficará desatualizado. Isso significa que na sua próxima contribuição, o PR pode dar alguns problemas. Para evitar isso, é preciso *sincronizar o seu fork* após o aceite do *pull request*, ou antes de enviar o seu próximo PR.

Vá na página do do seu *fork*, e na aba `Code` deve aparecer uma mensagem mais ou menos assim:

![image](https://user-images.githubusercontent.com/10078152/212377894-9c48b054-b6b4-4726-8eaa-517b7c7531c8.png)

Na mesma linha, é possível encontrar um link chamado `Sync fork`. Basta clicar aqui e clicar em `Update branch`, conforme as imagens a seguir:

![image](https://user-images.githubusercontent.com/10078152/212378315-a11ec309-518b-4f9d-acba-03d89830d530.png) ![image](https://github.com/php/doc-pt_br/assets/10078152/5e2dcdda-b353-4b14-b11b-defdfb603d1b)


Tenha algum cuidado com as opções `Discard`, que elas efetivamente apagam alguma alteração que você tenha feito localmente, sem considerar se as mesmas estão ou não no repositório oficial.