### Como ver o status dos arquivos editados

> git status
Mostra o nome dos arquivos que foram alterados no repositório


### Opções do git diff

> git diff
Mostra as linhas nos arquivos de como eram, e como ficaram
1 obs: Para navegar apertar "enter" para ir pra baixo
2 obs: Apertar "q" para sair do diff
3 obs: Você pode usar o comando "git diff FILE_PATH". Ex:git diff app/models/mercadolivre_helper.rb
Verificar a atualização do arquivo especifico usando o a "3 obs"

### Como criar uma branch
> git checkout -b feature/C2S-XXX(Número do card)
 
### Como subir o código na branch
> git add FILE_PATH 
Ex: git add app/models/mercadolivre_helper.rb

### Como desfazer um código
> git checkout FILE_PATH

### Como trocar de branch
> git checkout feature/XXXX


> git commit -m "Comentário do que foi feito"

### Envia o codigo para a branch remota, antes de fazer isso estava local
> git push
Se der o erro fatal: "The current branch feature/" você roda o comando sugerido. Ex git push --set-upstream origin feature/C2S-XXX


### Como puxar atualizações da branch master
* git checkout master
* git pull
* git checkout feature/C2S-XXX
* git merge master