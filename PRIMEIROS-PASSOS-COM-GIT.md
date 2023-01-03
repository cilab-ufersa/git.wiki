

## Criando o primeiro repositório
>  Repositórios são os diretórios do Git, pastas onde seus projetos e futuras alterações serão salvas e criamos o mesmo por meio do seguinte comando
    
    git init	

## Verificando a situação dos arquivos presentes dentro do repositório
    git status

## Criando um novo arquivo dentro do repositório
    git add

> Para adicionar arquivos específicos é necessário apenas que se modifique o tipo do arquivo em sua extensão

#### Exemplo da criação de um novo arquivo de texto
    git add novo_arquivo.txt

#### Exemplo da criação de um novo arquivo Markdown
    git add novo_arquivo.md

## Adicionando um usuário ao Git
 > Configurando e-mail    

     git config --global user.email "usuário.email.dominio.com"
 > Configurando usuário   

     git config --global user.name "nome_de_usuário"
     
## Commit

    git commit README.md
   
 > Commit é quando você decide salvar as alterações que fez no documento, então você da um commit por meio do seguinte comando
    
     git commit -m "comentario_aqui"
     
> O "-m" presente depois do comando serve pra possibilitar a adição de comentarios ao commit.

## Enviando os arquivos do repositório local pro repositório remoto 

 > O primeiro push que é feito, deve conter obrigatoriamente o nome do repositório remoto e também a branch especificada pra onde o push será feito.
 
     git push -u origin master
 > Nos demais é necessário apenas que se de o comando sem informações adicionais.
 
     git push
     
## Fazendo atualização do repositório local de acordo com o remoto

 > Atualizando os arquivos por meio do seguinte comando  
   
    git pull
    
> Os arquivos serão atualizados de acordo com a branch atual, atualizada no repositório remoto 

## Clonando um repositório remoto
    git clone <link do repositório>

> exemplo

    git clone https://github.com/cilab-ufersa/git.git

> é adequado que já se tenha uma pasta/diretório criado em sua máquina para que o repositório seja clonado e armazenado na mesma.

## Branchs
 > Branchs são ramificações do projeto principal, vamos imaginar que estamos desenvolvendo o front-end de um site em conjunto, e queremos criar uma variação de um Botão, sem alterar o código principal, criamos uma branch, uma variação do código principal sem alterá-lo a menos que se deseje como representado no diagrama abaixo.

![BRANCH](https://user-images.githubusercontent.com/100762620/210184683-9cde5648-139b-400a-8267-07deb8138abc.png)


> O "main" como definido, é o inicio do código padrão, também conhecido como "Master", é a linha cronológica principal, o que há nas extremidades são as branchs, variações do código principal.

##### Criando uma Branch 

     git branch <nome da branch>

 > se você deseja criar e já ir diretamente pra branch, basta adicionar o parâmetro "-b" depois antes do nome da branch

     git branch -b <nome da branch>

 > Para verificar as branchs existentes, usamos o seguinte comando

     git branch

 > Para excluir branchs, usamos o seguinte comando

     git branch
 > 

     
 > O master é o branch primário do Git, ele é como o código principal, o main, todas as branchs são uma variação do que o Master (Main) é.

## Checkout 
 > Quando criamos as Branchs, ramificações do código principal fora da linha cronológica central e comitamos todas as alterações da branch que estamos, podemos mudar de uma branch pra outra, no caso de um código extenso e com uma linha do tempo com muitas branchs, usaremos o checkout e iremos definir pra qual Branch iremos.

 > Imagine que temos a seguinte situação

![CHECKOUT](https://user-images.githubusercontent.com/100762620/210184724-fbad4455-59f7-426e-81db-ced98c3f2176.png)


 > No momento, estamos na Branch principal e queremos ir para a "BRANCH3", iremos prosseguir com o seguinte comando

     git checkout BRANCH_C

 > Estaremos agora na branch "BRANCH_C"



## Merge 
 > Imaginemos uma situação em qe dois merges são feitos ao mesmo tempo para a branch principal, ao mesmo tempo, então o git aciona um tratamento de colisão, manualmente você vai ver os dois códigos que foram comitados e decidir qual versão vai ser levado a branch principal,  merge é uma junção de versões diferentes do mesmo código e geralmente é usado pra tratar colisões de códigos, imaginemos também que você concluiu seu trabalho e deseja fazer com que ele retorne  aba principal, é necessário apenas que digite o comando

      git merge

 > depis de tratar as colisões, o código estará de volta a branch principal (Main)

![MERGE](https://user-images.githubusercontent.com/100762620/210184759-e5b5d0e7-8cfd-4ca6-837f-697612651460.png)


## Rebase
 > Quando utilizamos o "rebase", alteramos a raiz de algum fluxo de commits, digamos que começamos uma nova branch a partir de um determinado commit, visualizada da seguinte forma, aqui temos a branch principal (Main) e a partir de um segundo commit, criamos uma feature ramificada do segundo commit como mostrado no fluxograma
![REBASE 7](https://user-images.githubusercontent.com/100762620/210358751-f5583308-d24c-4370-9ea2-e63073ef4760.png)

 > Imaginando que todas as alterações presentes na BRANCH_B já foram concluídas e é hora de retornar a feature a linha cronológica principal de desenvolvimento, queremos levar tudo isso a linha principal, contando que já se esteja na feature baseado na ultima atualização que tivemos no main da seguinte forma, estando na feature eu darei o seguinte comando 
 > 
       git rebase main 
 > e então sua feature será alinhada a linha cronológica principal de desenvolvimento, lembrando que no momento em que você der o comando, dependendo da IDE, é necessário que se faça com muita paciência e cuidado, pois caso tenha acontecido algum commit na linha principal, a IDE irá entrar em modo de edição pra merges, onde você vai tratar as colisões presentes no código e após isso, seu fluxo ira ficar da seguinte forma
 
![REBASE 8](https://user-images.githubusercontent.com/100762620/210358795-c5e22744-036b-49a3-b135-ca482a12a0b5.png)

o "git rebase" deve ser utilizado mais em repositórios locais até que se tenha total controle, traz um melhor alinhamento com as outras features, mas deve ser usado com cuidado porque ele muda o histórico do Git 
 
## Git e Github

O git é um sistema de versionamento, ou seja, é uma linha do tempo dos seus códigos, arquivos diversos, dentre outros, possibilita que você vá a pontos específicos de alterações que você já fez  e possa desfazê-las, o Github serve como o local que você armazena essa mudanças em nuvem e não os perca, tendo em vista de que usando apenas o Git, o repositório que você está utilizando, é local, então é sempre importante usar um em conjunto com o outro, funcionam exatamente como o diagrama abaixo

![GITGITHUB](https://user-images.githubusercontent.com/100762620/208467353-7674499b-2336-4668-8105-a963ab58f1d8.png)
