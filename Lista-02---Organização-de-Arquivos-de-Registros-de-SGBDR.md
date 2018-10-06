# Lista 02: Organização de Arquivos de Registros de SGBDR

UFRJ   - Universidade Federal do Rio de Janeiro  
DMA/IM - Departamento de Matemática Aplicada do Inst. Matemática  
COS640: Construção de Banco de Dados - 2018.02  
Prof. Milton Ramirez

Data de Entrega: 10 de Outubro de 2018

## Especificação

Desenvolver uma banca de teste para a comparação de desempenho entre as três organizações básicas de “arquivos de registros” (file of records) usadas pelos SGBD Relacionais. Os indicadores de desempenho a serem levantados serão: (i) “total de blocos de memória utilizada” pelo arquivo de registros e pelas eventuais estruturas de apoio” e (ii) “o números de blocos acessados” para realizar cada umas das operações de DQL e DML especificadas abaixo. Essa medidas darão uma indicação indireta a respeito do espaço e tempo de acesso utilizados.


A base de dados a ser utilizada nos teste será a das Eleições Brasileiras de ano de 2018. Essa base de dados pode ser encontrada em formato CSV (ou TXT) no ”Repositório de Dados Eleitorais” do TSE, na aba “Eleitorado”, subconjunto “Atual”. Recomendamos a utilização da base de Eleitores e de Candidatos.


As três organizações básica de arquivos de registros a serem comparadas são: (i) “Heap”, (ii) “Ordenada” e (iii) “Hash”. Para essas duas últimas organizações, devem ser comparadas as duas possibilidades de escolha do “campo de ordenação/hash”, ou seja, a que utiliza um campo “chave” para ordenação/hash (aquela que “não” admite repetição de valores do campo de ordenação entre os registros no arquivo) e a que utiliza um campo “não chave” para ordenação/hash (ou seja, aquela que admite repetição de valores entre os registros). A organização baseada em Hash pode utilizar uma função básica do tipo “valor do campo” módulo “tamanho da tabela de hash”.


As operações a serem comparadas são: (i) INSERT, (ii) SELECT, (iii) DELETE. A operação de UPDATE foi considerada como sendo uma deleção seguida de uma inserção e, portanto, não deverá ser avaliada. Para todas as três operações devem ser testada as opções de operação com: 

Um registro individual.

Um conjunto de registros sem quaisquer relações entre os valores dos seus campos. No caso do SELECT a cláusula seria “WHERE campo IN (conjunto de valores)”.

Um conjunto de registros cujos valores de um dos seus campos (chave ou não) pertencem a uma “faixa de valores”. No caso do SELECT a cláusula seria “WHERE campo BETWEEN v_inicial AND v_final”. O campo pode ser chave ou não. No caso do Hash, considere se a função escolhida mantém ou não a ordenação pelo campo/key de hash.

Um conjunto de registros cujos valores de um, ou no máximo dois, de seus campos sejam valor fixos. Exemplo, seria “SELECT…WHERE sexo=’F’ AND uf=’RJ’.


No caso específico da operação de INSERT, ainda temos a operação de inserção da totalidade dos dados de uma relação.


Todos os arquivos, em qualquer dos tipos de organização, deverá ter um HEAD contendo informações gerais, tais como, esquema dos registros, tamanhos e localizações relativas dos campos e do registro como um todo (em particular, quando for o caso, ponteiro para as listas, tais como a lista de registros deletados) e timestamps de criação e alteração.


O Resultado a ser entregue será na forma e um relatório descrevendo: (i) as opções adotada no desenvolvimento dos testes, tais como, o tamanho do bloco de memória adotado, a descrição da base de dados, dos campos chaves, ou não, utilizados em ordenações e funções de Hash, a(s) função(ões) de Hash, a estrutura dos HEADs dos arquivos, etc; (ii) tabelas com os valores dos indicadores de desempenhos levantados durante os testes e (iii) uma conclusão comparativa a respeitos dos resultados obtidos, finalizando com a recomendação de qual organização adotar em quais casos. 