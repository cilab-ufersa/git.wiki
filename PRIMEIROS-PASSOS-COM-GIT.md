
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
  

