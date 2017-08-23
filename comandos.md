### Wiki Comandos

a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
> cat -n <nome_arquivo>

b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
> find . -type f | wc -l *.java | sort -nr

3. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
>ls *Test.java | wc -l

4. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
>grep -ls main *.java