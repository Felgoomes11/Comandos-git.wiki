Comandos do Git:

git init: Inicializa um novo repositório Git em um diretório. Cria uma pasta oculta chamada .git onde todos os dados do repositório são armazenados.

git clone: Copia um repositório remoto para o seu computador. Cria uma cópia completa do histórico do repositório, permitindo trabalhar localmente.

git add: Adiciona arquivos ou alterações ao índice (staging area), preparando-os para o próximo commit. Você pode usar git add . para adicionar todos os arquivos ou especificar um arquivo.

git commit: Salva as alterações que você adicionou ao índice. É uma boa prática escrever uma mensagem clara descrevendo o que foi alterado.

git status: Mostra o estado atual do repositório, incluindo arquivos modificados, adicionados ou que ainda não foram rastreados.

git log: Exibe um histórico dos commits, mostrando a ID do commit, autor, data e mensagem.

git branch: Lista todas as branches no repositório. Você pode criar uma nova branch com git branch nome-da-branch e deletar com git branch -d nome-da-branch.

git checkout: Permite alternar entre branches ou restaurar arquivos. Por exemplo, git checkout nome-da-branch muda para a branch especificada.

git merge: Combina alterações de uma branch (como uma feature) com a branch atual. É comum usar após concluir o desenvolvimento em uma branch.

git pull: Atualiza seu repositório local com as mudanças do repositório remoto, fazendo um fetch e um merge automaticamente.

git push: Envia seus commits locais para um repositório remoto, tornando as alterações disponíveis para outros.

git stash: Salva temporariamente alterações não comitadas, permitindo que você retorne a um estado limpo do repositório.

git remote: Gerencia repositórios remotos. Comandos como git remote add origin url conectam seu repositório local a um remoto.

git tag: Cria marcadores em pontos específicos da história do repositório, frequentemente usados para versões.