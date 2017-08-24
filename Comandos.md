# Linux Commands

**Comando para exibir o conteúdo de um arquivo, com as linhas numeradas**

`cat <nome do arquivo> -n`

**Comando para apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas**

`wc -l  *.java | sort -r`

**Comando para contar quantos arquivos com o sufixo teste.java estão presentes em um dado diretório**

`ls *teste.java | wc -l`

**Comando para listar todos os arquivos .java que contêm em seu conteúdo a sequência de caracteres main**

`grep --include=*java -R main | cut -f 1 -d ":"`