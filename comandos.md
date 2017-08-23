### Wiki Comandos

a. Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.
> cat -n <nome_arquivo>

b. Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.
> find . -type f | wc -l *.java | sort -nr

c. Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.
>ls *Test.java | wc -l

d. Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.
>grep -ls main *.java

---

#### Atividade Supervisionada 23/08
i. Qual a função do comando history?
> Mostra o histórico de comandos executados no terminal.

ii. Qual o utilitário empregado para exibir a documentação de determinado comando?
> man ls

iii. Qual a função do utilitário ou comando rsync?
> Transferência de arquivos.

iv. Qual o comando para acompanhar as mudanças em um arquivo de texto, por exemplo, um arquivo de log?
> Uma possibilidade seria utilizando o tail.
