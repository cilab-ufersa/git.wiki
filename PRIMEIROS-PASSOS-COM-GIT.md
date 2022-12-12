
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
```mermaid
graph LR
A((Main))
 --> B{{Botão Verde}}
B --> C{{Botão Azul}}
A --> E((Master))
E --> G((Master))
G --> H((Master))
A --> F{{Botão Vermelho}}
```
> O "main" como definido, é o inicio do código padrão, também conhecido como "Master", é a linha cronológica principal, o que há nas extremidades são as branchs, variações do código principal.

## Criando uma Branch 

     git branch botãoazul
     
 > O master é o branch primário do Git, ele é como o código principal, o main, todas as branchs são uma variação do que o Master (Main) é.
## Git e Github

```mermaid
graph LR
A(Repos)
A --Git Pull--> B(Repositório Remoto)
B --Git Push--> C(Repositório Local)
C ----> A(Repositório Local)

```
O git é um sistema de versionamento, ou seja, é uma linha do tempo dos seus códigos, arquivos diversos, dentre outros, possibilita que você vá a pontos específicos de alterações que você já fez  e possa desfazê-las, o Github serve como o local que você armazena essa mudanças em nuvem e não os perca, tendo em vista de que usando apenas o Git, o repositório que você está utilizando, é local, então é sempre importante usar um em conjunto com o outro.
     