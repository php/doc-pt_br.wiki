`TODO Ainda incompleto. Documentando causas e soluções para os repositórios fork que nunca sincronizam


## Repositórios *fork* eternamente dessincronizados

O GitHub é uma hospedagem `git` muito boa no geral, porém a funcionalidade de *squash* (esmagar) commits no momento do *merge* causa problemas que podem ser apavorantes às pessoas com pouco ou nenhum domínio da ferramenta `git`.

Em resumo, utilizar *squash merges* em conjunto com repositórios *fork*, deixa os repositórios *fork* eternamente divergentes, e a divergência só cresce com o tempo. E isso por sua vez decorre do fato que, ao contrário da intuição, os merge commits não unificam a história de dois repositórios separados, mas apenas documentam em um repositório que um commit tem duas dependências locais, ao invés de uma.

Vamos ver isso no caso específico dos repositórios do Manual do PHP. Existe o repositório **oficial** hospedado no GitHub. Desse repositório GitHub, cs colaboradores fazem um **fork**. E por fim, para trabalhar diretamente com os arquivos, é criado um terceiro repositório **local**, através do comando `git clone`.

Apesar de em um primeiro momento os três repositórios "nascerem" iguais, eles podem (e provavelmente vão) divergir livremente. O máximo de relação que existe entre os repositórios é que eles tem muitos commits individuais em comum, e que, para além disso, há uma marcação no repositório **fork** (B) que que o liga com o **oficial** (A), e uma marcação no repositório **local** (C) que o liga com repositório oficinal. Mas repare, não há links nas direções opostas. Ou seja, C fala com B, e B fala com A, mas só isso.

Agora vamos ver como é o dia a dia. Depois de criados os repositórios fork e local, são feitos variados commits no repositório local, até o ponto que a alteração é considerada pronta e pode ser enviada. Porém o processo de envio é feito em fases. Primeiro os repositórios local e fork são sincronizados via um `git pull`, de C para B. Mas para enviar a alteração de B para A, não é utilizado o protocolo git, mas sim as telas do GitHub, e é nesse momento que é possível fazer um *squashed commit*.

Um commit esmagado é implementado internamente como:

* Um *novo* commit normal em A;
* Um *novo* commit merge em B;
* Não tem efeitos imediatos em C.

Vamos dizer que foram criados os commits `1`, `2` e `3` no repositório local. Após o push, eles passam a existir também no repositório fork. o *pull request* é aberto contra o repositório oficial, que depois de um tempo é aceito. No momento que é aceito, é criado um novo commit `4`, apenas no repositório oficial e que não se parece com nenhum outro commit anterior, e é criado um merge commit `5`, apenas no fork, que também não se parece com nenhum commit do repositório oficial.

















