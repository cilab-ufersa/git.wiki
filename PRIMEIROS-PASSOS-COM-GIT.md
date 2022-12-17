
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
> é adequado que já se tenha uma pasta/diretório criado em sua máquina para que o repositório seja clonado e armazenado na mesma.

## Branchs
 > Branchs são ramificações do projeto principal, vamos imaginar que estamos desenvolvendo o front-end de um site em conjunto, e queremos criar uma variação de um Botão, sem alterar o código principal, criamos uma branch, uma variação do código principal sem alterá-lo a menos que se deseje como representado no diagrama abaixo.

![FLUXO_BRANCH](https://user-images.githubusercontent.com/100762620/208255885-09ad9c5d-9ccf-4b1b-a65c-bff71b444115.png)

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

![CHECKOUT](https://user-images.githubusercontent.com/100762620/208264551-e9c29db2-1c63-42bc-a157-1dd20a13babe.png)

 > No momento, estamos na Branch principal e queremos ir para a "BRANCH3", iremos prosseguir com o seguinte comando

     git checkout BRANCH3

 > Estaremos agora na branch "BRANCH3"



## Merge 
 > Imaginemos uma situação em qe dois merges são feitos ao mesmo tempo para a branch principal, ao mesmo tempo, então o git aciona um tratamento de colisão, manualmente você vai ver os dois códigos que foram comitados e decidir qual versão vai ser levado a branch principal,  merge é uma junção de versões diferentes do mesmo código e geralmente é usado pra tratar colisões de códigos, imaginemos também que você concluiu seu trabalho e deseja fazer com que ele retorne  aba principal, é necessário apenas que digite o comando

      git merge

 > depis de tratar as colisões, o código estará de volta a branch principal (Main)

![FLUXO_MERGE](https://user-images.githubusercontent.com/100762620/208257374-e91f215d-9edd-4096-a1be-b3e95e2b262d.png)


## Git e Github

```mermaid
graph LR
A(Repos)
A --Git Pull--> B(Repositório Remoto)
B --Git Push--> C(Repositório Local)
C ----> A(Repositório Local)

```
O git é um sistema de versionamento, ou seja, é uma linha do tempo dos seus códigos, arquivos diversos, dentre outros, possibilita que você vá a pontos específicos de alterações que você já fez  e possa desfazê-las, o Github serve como o local que você armazena essa mudanças em nuvem e não os perca, tendo em vista de que usando apenas o Git, o repositório que você está utilizando, é local, então é sempre importante usar um em conjunto com o outro.
     