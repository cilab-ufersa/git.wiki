## Criando o primeiro repositório 
######  Repositórios são os diretórios do Git, pastas onde seus projetos e futuras alterações serão salvas e criamos o mesmo por meio do seguinte comando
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

     git config --global "usuário.email.dominio.com"
 > Configurando usuário   

     git config --global "nome_de_usuário"


## Branchs
```mermaid
graph LR
A((Main))
A --> B((Botão Verde))
B --> C((Botão Azul))
A --> E((Master))
E --> G((Master))
G --> H((Master))
A --> F((Botão Vermelho))



