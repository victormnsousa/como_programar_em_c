# 1.2 - O que é um computador?

Os computadores processam _dados_ sob o controle de conjuntos de instruções chamados _programas de computador_. Estes programas conduzem o computador através de um conjunto ordenado de ações especificado por pessoas chamadas _programadores de computador_; 

Os vários dispositivos são chamados de hardware; e os vários programas são chamados de software; 

# 1.3 - Organização dos computadores 

* 1- Unidade de entrada (input unit):Obtém as informações  (dados e programas) dos vários dispositvos de entrada e coloca  disposição para serem processadas. Maior parte é fornecida por teclados; 

* 2 - Unidade de saída (output unit). Leva as informações processada para dispositivos de saída (output devices) como exibição em tela ou papel; 

* 3 - Unidade de memória (memory unit): Seção de armazenamento do computador com acesso rápido e capacidade relativa baixa; Conserva informações fornecidas pelas unidades de entrada para estarem imediatamente disponiveis para processamento quando se fizer necessário; Também conserva as informações processadas até que sejam enviadas para dispositivos de saída; 

* 4 - Unidade aritmética e lógica: Seção de fabricação do computador. Ela é responsável pela realização dos cálculos; Contém mecanismos de decisão 

* 5 - Unidade Central de Processamento (CPU); Seção administrativa do computador; Responsável pela supervisão do funcionamento das outras funções; Informa a unidade de entrada quando as infos devem ser lidas na memória, saída, etc. 

* 6 - Unidade de memória secundária (secondary storage unit) Seção de armazenamento de alta capacidade e de longo prazo do computador. Os programas que não estã osendo utilizados no momento são armazenados no disco até que sejam outra vez necessários; 

# 1.4 - Processamento em Lotes (Batch Processing), Multiprogramação e Tempo Compartilhado (Timesharing) 

Os primeiros computadores eram capazes de fazer apenas uma trabalho ou tarefa de cada vez; chamado de processamento em lotes de usuário único; 

os usuários normalmente enviavam as tarefas ao centro computacional em pilhas de cartões perfurados; 

Pensando na maior otimização dos recursos do computador, criaram-se operações simultâneas de muitas tarefas do computador; 

Time Sharing é um caso especial da multiprogramação na qual os usuários podem ter acesso ao computador através de dispositivos e entrada/saída ou terminais; Pode haver dezenas de usuários compartilhando o computador ao mesmo tempo; 

# 1.5 Computação pessoal, Computação distribuída e computação cliente/servidor; 

_Computação pessoal_ tornou-se realidade somente em 1981 com o IBM Personal Computer e popular em 1997 com a Apple Computer; 

Eles não eram suficientemente poderosos para serem utilizador por vários usuários mas se conectavam por rede;

A _computação distribuída_ é a quando a carga de trabalho computacional de uma organização passou a ser realizada em redes para locais ao invés de uma instalação central de informática; 

Os computadores já eram suficientes para manipular as exigências de cada usuários e as tarefas básicas de comunicação de um para outro computador; 

Com o avanço da computação as informações podem ser facilmente em redes de computadores, ondea lguns deles chamados de _servidor de arquivo (file servers)_, oferecem depósito comum de programas e dados que podem ser usados pelos _clientes_; Daí o termo _cliente/servidor_;

O C e o C++ tornaram-se uma das principais linguagens para a criação de software destinado a sistemas operacionais, redes de computadores e aplicações cliente/servidor; 

# 1.6 Linguagens de Máquina, Linguagens Assembly e Linguagens de Alto Nível

Algumas linguagens são entendidas diretamente pelo computador, outras exigem passos intermediários de tradução. 

Geralmente, _linguagens de máquina_ consistem em _strings_ de números 0s e 1s;
* Programa em linguagem de máqui que soma o pagamento de horas extras
~~~MachinaLanguage
+1300042774
+1400593419
+1200274027
~~~
Abreviações parecidas com o inglês passaram a ser utilizadas para representar as operações elementares. Foram então, desenvolvidos os _programas tradutores_, chamados de _assemblers;

Eles convertem programas em linguagem _assembly_ para linguagem de máquina na velocidade ditada pelo computador; 

* Programa que soma o pagamento de horas extras ao salário
~~~Assembly
LOAD BASE
ADD  EXTRA
STORE BRUTO
~~~

Para acelerar o processo, foram desenvolvidas _linguagens de alto nível_; é possível escrever instruções simples para realizar tarefas fundamentais que parecem com o idioma comum e contém notações matemáticas normalmente usadas; 

Os programas de computador que convertem para o nível de _linguagem de máquina_ são chamados de _compiladores_; 

* Programa de alto nível para pagamento de horas extras
~~~
Bruto = Base + Extra
~~~

# 1.7 A história do C

O C foi desenvolvido a partir de duas linguagens anteriores o BCL e o B.O BCPL; Ken Thompson modelou muitos recursos em sua linguagem B utilizando recursos similares; e criou as primeiras versões do sistema operacional UNIX nas instalações do Bell Laboratories em 1970; 

A linguagem foi implantada oficialmente em 1972; tornou-se amplamente conhecida como a linguagem do desenvolvimento do sistema operacional UNIX; A maioria dos sistemas operacionais foram escritos em C; e a linguagem ficou disponível para a maioria das máquinas; 

A publicação do livro The C Programming Language de Kernighan e Ritchie fizeram com que a linguagem recebesse muita atenção; Trata-se de um dos livros de informática mais importantes de todos os tempos; 

A linguagem foi padronizada em 1989; e a segunda versão publicada do livro reflete esta versão; 

# 1.8 A Biblioteca Padrão (Standard Library) do C

Os programas em C consistem em módulos ou elementos chamados de _funções_; 

No universo da linguagem, existem duas partes a serem aprendidas: a linguagem em si e como usar as funções da bibilioteca; 

Evite inventar a roda; use elementos existentes; _reutilização de software_ é o segredo do desenvolvimento da programação orientada a objetos; 

Vamos usar: 
* Funções da C Standard Library
* Funções criadas por você mesmo
* Funções criadas por outras pessoas e colocadas à sua disposição 

# 1.9 Outras linguagens de alto nível

FORTRAN, IBM, entre 1954 e 1957 para ser usado em aplicações científicas e de engenharia que exigem cálculos matemáticos complexos; 

COBOL, desenvolvido em 1959 em uma parceria entre fabricantes de computadores, usuários governamentais e indústria; utilizado para aplicações comerciais que necessitam manipulação precisa e eficiente de grandes volumes de dados; 

PASCAL, contemporanêo ao C; 

# 1.10 Programação Estruturada 

Nos anos 60, os cronogramas de desenvolvimento de software estavam atrasados e os orçamentos estourados; O desenvolvimento é uma atividade muito mais complexa do que o imaginado; 

Começou-se a organizar em esforços de pesquisa a _programação estruturada_: um método disciplinado de escrever programas claros, nitidamente corretos e fáceis de modificar; 

# 1.11 Fundamentos do Ambiente C 

Todos os sistemas C são constituídos em três partes: o ambiente, a lignaugem e a C Standard Library; 

Normalmente os programas passam por seis fases para serem executados: edição, pré-processamento, compilação, linking (ligação), carregamento e execução; 

A primeira fase consiste na edição do arquivo com a extensão _.c_, realizado com um _programa editor_; 

Depois, o programador emite o comando de compilar o programa; quando o compilador traduz o programa em C para o código de linguagem de máquina; Em C, um programa pré-processador é executado antes da fase de tradução começar; 

A quarta fase é o linking; os programas normalmente contêm referências a funções definidas em outros locais como bibliotecas padrão ou de um grupo de programadores; O _linker_ faz a ligação entre o _código objeto_ com o _código das funções_ para criar uma _imagem executável_. 

**cc bemvindo.c

A quinta fase é chamada _carregamento_; Um programa deve ser colocado na memória antes que possa ser executado pela primeira vez;

E, finalmente, o computador executa as instruções do programa, uma após a outra; 

# 1.12 Observações gerais sobre C e este livro

O C é uma linguagem difícil; é normal encontrarmos utilizações estranhas, distorcidas e complicadas; um péssimo hábito da programação; 

O livro é destinado para programadores iniciantes e será dado a ênfase à elaboração de programas bem estruturados e de fácil leitura; 

KEEP IT SIMPLE; 

# 1.14 Programação orientada a Objetose C++

Desenvolvido em 1986, o C++ fornece muitos recursos para a _programação orientada a objetos_;

_Objetos_ são _componentes_ reutilizáveis de software que modelam itens do mundo real.

página 36/692. 

# 2.2 Um programa simples em C: imprimir uma linha de texto

~~~C
main()
{ 
printf("Bem vindo ao C!"\n);
} 
~~~

A linha manda o computador realizar uma _ação_; 

Uma string pode ser uma chamada para uma _string de caracteres_, uma _mensagem_ ou um _valor literal_; 

Toda a linha é chamada de _instrução_;

Todas _instruções_ devem terminar com **;**; 

A barra invertida "\" é chamada de _caractere de escape_; 

|Sequência de escape | Descrição |
| ----------------- | -----------| 
| \n | Nova linha. Posiciona o cursor no ínicio da nova linha. |
| \t | Tabulação horizontal. Move o cursor para a próxima marca parada de tabulação | 
| \r | CR (Carriage Return). Posiciona o cursor no inicio da linha atual: não avança para a próxima linha| 
| \a | Alerta: Faz soar a campainha do sistema | 
| \\ | Imprime um caractere de barra invertida em uma instrução _printf_ |
| \" | Aspas duplas. Imprime um caractere de aspas duplas em uma instrução _printf_ | 

# 2.3 Outro programa simples em C: Somar dois números inteiros

~~~C
#include <stdio.h> 
main()
{
    int inteiro1, inteiro 2, soma; 
    printf("Entre com o primeiro inteiro:\n");
    scanf("%d , &inteiro1); 
    printf("Entre com o segundo inteiro:\n");
    scanf(%d, &inteiro2);
    soma = inteiro1 + inteiro2;
    printf("A soma é: %d\n", soma);
return 0;
} 
~~~

As expressões **inteirol, inteiro2 e soma** são os nomes das _variáveis_; uma variável é uma posição na memória onde um valor pode ser armazenado para ser utilizado por um programa; 

Em nosso programa, são do tipo **int** e contém valores _inteiros_; 

Todas as variáveis devem ser declaradas com um nome e um tipo de dado imediatamente após a chave esquerda; 

Um nome de variável em C é qualquer _identificador_ válido. Um _identificador_ é uma série de caracteres que consistem em letras, dígitos e sublinhados que não começam com um digito; 

As declarações devem ser colocadas depois da chave e antes de _qualquer instrução_; 

Alguns conceitos que podemos aprender com o programa: 

* O argumetno **&d** é um _string de controle de formato_, indicando o tipo de dado que deve ser fornecido pelo usuário; a letra **d** siginifica _decimal integer_, ou seja, o dado é um número inteiro; 

* O **%** é considerado um _caractere de escape_ e a combinação **%d** é uma sequência de escape; 

* O **&** é um _operador de endereço_; quando combinado com o nome da variável, diz ao **scanf** o local na memória onde a variável está armazenada; 

* Este tipo de interação é chamada de _computação conversacional_ ou _computação interativa_ ;

* A _instrução de atribuição_ **soma = inteiro1 + inteiro2;** calcula o valor da soma das variáveis utilizando o _operador de atribuição_ **=**; 

* Os operadores **=** e **+** são chamados _operadores binários_ porque cada um deles tem _dois operandos_; 

* a _instrução_ **return 0** passa o valor 0 como volta para o ambiente do sistema operacional, indicando que foi executado satisfatoriamente; serve para relatórios de erros e falhas de execução; 

# 2.4 Conceitos sobre Memória

Nomes de variáveis correspondem realmente a _locais_ na memória do computador; 

Todas _variáveis_ possuem um _nome_, um _tipo_ e um _valor_; 

O processo de levar(ler) as informações para um local de memória é chamado de _leitura destrutiva (destructive read-in); 

Quando um valor é lido em um local da memória, o processo é chamado de _leitura não destrutiva_ 
# 2.5 Aritmética em C

A maioria dos programas em C realiza cálculos aritméticos; 

Todos os operadores aritméticos são operadores binários; 

As expressões aritméticas em C devem ser escritar no _formato linear (stright-line form)_, de forma que todos os operadores e operando apareçam em uma única linha; 

| Operador em C | Operador aritmético | Expressão algébrica | Expressão em C | \n
| -------------| --------------------| -------------------| ---------------|\n
| Adição | + | f+7 |  f + 7 | \n
| Subtração | - | p-c | p - c | \n
| Multiplicação | * | BM | b * m | \n
| Divisão | / | x/y | x / y | \n
| Resto | % | R mod s | r % s | \n 

Os parenteses podem ser utilizados para impor a ordem dos cálculos segundo uma sequência desejada pelo programador; 

Os parenteses estão no mais alto nível de precedência; Em parenteses aninhados ou embutidos, o mais interno é calculado em primeiro lugar; 

Depois, seguem as regras aritméticas; 

# 2.6 Tomada de decisões: operadores de igualdade relacionais

As instruções executáveis em C realizam _ações_ ou tomam decisões; 

Vamos apresentar uma versão simples da _estrutura de controle_ **if** que permite que um programa tome decisões; 

A decisão será tomada com base na veracidade ou falsidade de alguma instrução ou fato; 

Eles recebem o nome de _condição_; 

Se a _condição_ for atendida no corpo da estrutura **if** não é executada; Se a _condição_ não for atendida, a _instrução_ não é executada; 

* Operadoradores de igualdade

| Algébrico| C | Exemplo de Condição em C | Significado|\n
| --------| ---| -----------------------| ------------|\n
| = | == | x == y | x é igual a y | \n
| \= | != | x != y | x não é igual a y | \n 

* Operadores relacionais 


| Algébrico| C | Exemplo de Condição em C | Significado|\n

| --------| ---| -----------------------| ------------|\n
| > | > | x > y | x é maior que y |\n 
| < | < | x < y | x é menor que y |\n 
| _ > | >= | x >= y | x é maior que ou igual a y | \n
| _ < | <= | z <= y | x é maior que ou igual a y | \n

As condições em estruturas **if** são construídas usando os _os peradores de igualdade e relacionais_; 

Os _operadores relacionais_ possuem o mesmo nível de precedência e são associados da esquerda para a direita; 

Os _operadores de igualdade_ possuem nível de precedência menor do que o dos _operadores relacionais_; também são associados da esquerda para a direita; 

O _operador de igualdade_ deve ser lido como "é igual a" e o _operador de atribuição_ deve ser lido como "obtém"ou "recebe"; 

Confundir operadores pode não trazer erro de sintaxe, e sim erros lógicos sútis; 

* Programa para usar as instruções if, operadores relacionais e de igualdade

~~~C 
#include <stdio.h> 
main()
{ 
int num1, num2;
printf("Entre com dois inteiros e lhe direi\n");
printf("o relacionamento que eles satisfazem");
scanf("%d %d, &num1, &num2); 
    if(num1 == num2)
        printf("%d é igual a %d\n", num1, num2);
    if (num1 != num2)
        printf("%d não é igual a %d\n", num1, num2); 
    if (num1 < num2) 
        printf("%d é menor que %d\n", num1, num2);
    if (num1 > num2)
        printf("%d é menor que ou igual a %d\n", num1, num2);
    if (num1 <= num2)
        printf("%d é maior ou igual a %d\n", num1, num2); 
return0
} 
~~~

* Operadores e associatividade

| Operadores | Associatividade | \n
| -----------| ---------------| \n
| () | Esquerda para direita | \n
| * / % | Esquerda para direita | \n 
| + - | Esquerda para direita | \n
| < <= > >= | Esquerda para direita| \n
| == != | Esquerda para direita | \n
| = | Direita para esquerda | \n 

* Palavras reservadas da linguagem

**auto, break, case, Char, const, continue, default, do, double, else, enum, extern,
float, for, goto, if, int, long, register, return, short, signed, sizeof, static,
struct, switch, tydef, uniom, unsigned, void, volatile, while**

Fazer os exercicios ??????????????




