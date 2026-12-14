//////////
Tabelas
/////////

T000 - Tabela dos Mandantes
T001 - Tabela das Empresas
T002 - Tabela dos Idiomas
KNA1 - Tabela dos Clientes
VBRK - Tabela das Faturas de Venda
VBRP - Tabela dos Items da Fatura
LFA1 - Tabela dos Fornecedores
MARA - Tabela dos Materiais
MAKT - Tabela de Descrição dos Materiais
ICON - Tabela do Ícones
KNB1 - Tabela de Dados específicos de Cliente por Empresa
KNVV - Tabela dos Dados do Cliente por Dados de Vendas




//////////
Transações
/////////


SE16 - CONSULTAR Tabelas
SE10 - Ordens de Transporte
STMS - Gestão do transporte das ordens
SE11 - Dicionário de Dados
SE80 - Browser de todos os  objectos 
SM30 - Ecrãs de manutenção
SE93 - Criar transações
SE54 - Criar cluster de ecrãs de manutenção
SM34 - Visualizar os clusters de ecrãs de manutenção
SM12 - Situações de Emergência
SE38 - Criar/modificar programas
SE91 - Consultar/modificar mensagens devolvidas ao utilizador
ST22 - Possui todos os 'dumps' da máquina
SE37 - Aceder aos módulos de função
SE24 - Criar Classes Globais
SE36 - Base de Dados Lógicas
SA38 - Exclusiva p/ executar programas
VF03 - Consultar faturas
SE41 - Barra de botoes
SLIN - Verificação semântica (verificar totalmente os erros do programa)
SLXT - Colocar transações em ordem de transporte
SM37 - Consultar execuções em background
AL11 - Permite aceder à pastas remotas do SAP
CG3Z - Colocar ficheiro em pasta remota
GS01 - Criar SET
SHDB - Criar gravações de BATCH INPUT
STRANS - Criar transformações XML
SOST - Lista de Emails
SE51 - Criar ecrã p/ Programação de Diálogo
SP01 - Consultar qlq Spool da máquina
SPAD - Consultar dispositivos de saída
SMARTFORMS - Consultar, criar ou eliminar smartforms
SE78 - Imagens do sistema
SO10 - Criar textos include p/ formularios smartforms
SMARTSTYLES -  Criar estilos p/ formularios smartforms
SE71 - Manipular um SAP Script
SFP - Manipular um ADOBE Form
SPROXY
SM59 - Conexões configuradas na máquina
SOAMANAGER - Gerir Webservices
SE18 - BAdis


AD_SMTADR -> Elemento de Dados de email's


/////
SYST -  Estrutura para consultas TODAS as variáveis de Sistema
////

////
CL_ABAP_CHAR_UTILITIES - Classe de Utilitários interessantes para SAP
////



//////////
Atalhos
/////////

F3 - VOLTAR ATRÁS UM ECRÃ
F8 - EXECUTAR PROGRAMA
/n - Volta para o ecrã inicial
F1 - Ajuda informativa
F4 - Ajuda de Pesquisa (apenas com lupas)






/////////////
Controlo de Versoes
/////////////

"Encomendas" onde guardamos os nossos objetos.

Guarda uma referencia sobre todos os objetos que foram trabalhados.


	Ordens Workbench -> + utilizada (tabelas,classes,objetos...)
	Ordens Customizing -> - utilizada
	Transporte de Cópias -> raramente utilizada (tira snapshot da máquina e replica noutra)

	Status da Ordem:
		-> Modificavel
		-> Liberado (Impossivel de modificar)



/////////////
Sistema de transporte
/////////////

É um mecanismo através do qual nos pegamos numa ordem de transporte LIBERADA e pegamos no seu conteúdo e replicamos
para um sistema de destino.



////////
Códigos de Aviso
////////

0 - Exito
4 - Aviso
8 - Erro



/////////
//Dicionário de dados
/////////


Classe de entrega:    A - Para guardar dados que resultam de negocios
					Data browser: ->Exibicao/atualizacao permitida com restricao
		      
		      C - Parametrizacao
					Data browser: ->Exibicao/atualizacao permitida


Client = Mandante
Customer = Cliente

Duplo clique no elemento de dados para ver em maior detalhe


Criar elemento de dados:

	-> Algo simples: Tipo incorporado
	-> Algo mais especifico c/ outras caracteristicas: Necessária a criação de um Dominio

		Criar Dominio:

			-> Definicao: Preenchimento do formato
			-> Caracs de Saida: 
				
				-> Criação do dominio depende da necessidade de Rotina de Conversão.
			
				-> Ou caso haja necessidade de trabalhar com valores negativos, ativar "Sinal +/-"

				-> Ou caso haja necessidade de trabalhar com letras maisculas, ativar "Letras Maiusculas"
			
			-> Interv. valores:

				-> Caso seja expectavel utilizar um valor de um grupo de valores

				-> Tabela de Valores: Validação da chave primaria que pode ser utilizada noutra tabela como chave estrangeira 
		           evitando inconsistencia



Campos:


	Tipos dos campos de chave externa: 
			
			-> 2º 
			-> 3º

	Cardinalidade:  Relação sempre de 1 - CN




Campos Moeda / Quantidade:

	-> Campos de montante ou de quantidades têm que ter esses campos definidos neste TAB.



Indices:

	-> Ou chaves secundárias, utilizados quando a tabela for lida por campos que não são a chave primária


Configuracoes Tecnicas:

	-> Parametros de memoria logicos:

		-> Categoria de Dados: User ou User1 (é indiferente)
		-> Categoria de Tamanho: Analisar o tamanho que poderá ser necessário


Estrutura Appendice:

	-> Permite acrescentar campos em tabelas que vêm de fábrica



Categoria de Ampliacao:

	-> Colocar sempre "não ampliavel" para retirar aviso amarelo
				


////////
Criacao de tabela
////////


Nome da tabela:  Z 

				
					
		


////////
Pacotes
////////

Serve para guardar objetos, paralelismo com guardar livros num determinado lugar da estante



//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////


//////
Indices
//////

Campos: Sempre o mandante + o campo pretendido





//////
Tabela de Texto
//////

Pesquisa de elementos de dados rapida:

	-> SE11-> F4 na "Categoria de Dados" -> Pesquisar elemento de Dados:
				
								->
	

								->
								->


//////
Ecras de Manutencao
//////

Apenas aplicavel a tabelas do Tipo C



//////
Criar transacao (SE93)
//////

Transacao com parametros

Transação -  A que pretendermos

Ignorar 1ª tela - visto

Herdar caracteristicas GUI - visto

VIEWNAME- NOME_DA_TABELA
UPDATE -  X



///////
Criar cluster de ecras de manutencao (se54)
/////////

Process. Cluster Vsao
ZV_XXXXXX
		
clicar em estrutura de objeto na aba esquerda

*Continuação na imagem*

De seguida, selecionar ambas as linhas e clicar em dependencia de campos.

			

						

//////
View
//////

Verificar se faz sentido criar uma view para otimizar a leitura de dados da BD

ZV_XXXXXX

Tabelas / condicoes views:
	-> Indicar as duas tabelas na coluna "Tabelas"







//////////
Ajudas de Pesquisa (se11)
//////////


ZSH_XXXXXXXX

AJUDA DE PESQUISA ELEMENTAR

Metodo de Selecao: tabela ou visao da bd

Tipo de dialogo: D ou C

Parametros: Se for para mostrar (IMP); Se for pra devolver(EXP)





/////////
Objeto de Bloqueio
/////////

Protege a base de dados impedindo o acesso de 2 users ao mesmo tempo.



/////////
Estrutura
/////////


Cada linha é um estrututa, e cada campo é um elemento de dados
Ter em atenção a categoria de ampliação.





/////////
Tipo de tabela
/////////

Template para listas de linhas (matriz)




/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////



CAPÍTULO 2




SE38 - Após construção de programa, é boa pratica criar um "f1" para auxiliar o utilizador final com ajudas

Nomenclatura: ZFABAP_JUL2022_DEMO01_RJFS

Título: *A definir pelo cliente* e obrigatório

Atributos:


	-> Tipo: 1 - Programa Executável 
		 F - Grupo de Funções
		 I - Programa Include
		 M - Pool de módulos (para utilizar futuramente)
		 S - Pool de subrotinas (caiu em desuso, mas algum cliente mais antigo pode ainda ter)

	-> Status: Não mexer

	-> Grupo de autorizações: Não classificado

	-> Aplicação: Não mexer


Para verificar as versões do programa:
	
	-> Utilitario -> Versoes -> Administracao Versoes


Instruções:

	Para escrever -> WRITE 'TESTE'.



DEBUG:

	SY-SUBRC: Variável de sistema com o código de retorno de uma instrução
		  Se for igual a zero significa que está tudo bem, se for diferente há um erro

	Breakpoint: O fluxo do programa é interrompido smp que é atingido
	Watchpoint: Breakpoint condicional, ou seja, depende de condições definidas pelo programador.


	F5 - Avançar para a linha seguinte
	F6 - 
	F7 - Executa uma função, módulo etc, individualmente até ao seu fim.
	F8 - Executa o programa até ao fim ou até ao próximo breakpoint




	Definir breakpoints em determinadas instruções: 


		(ecrã do breakpoint) -> Pontos de Parada -> Pto. parada em -> Ponto de parada em instrução
	
		
		

Programa começa sempre com o "START OF SELECTION"
"END OF SELECTION" pode se utilizar no fim da secção, apesar de obsoleto. No entanto, é
utilizado em bases de dados lógicas.


Tipificacoes Locais: Semelhante ao que foi feito na SE11, no entanto apenas será visivel no interior
do programa



Como criar tipificações locais (elementos de dados, estruturas, tabelas...)?

	Ao utilizar "TYPES" significa que estamos a criar uma tipificação.





Estrutura Local:

	-> nomenclatura: wa_xxxxx

	-> Corresponde a uma linha com 1 ou + campos

	-> É necessária para permitir ler as linhas da tabela, pois funciona como uma 'work area'



Declarar Constante:

	-> Keyword: CONSTANTS
	-> Nomenclatura: k_xxxxx
	-> Os "TYPES" estão no formato interno e por isso é necessário tratá-los como tal.


Estruturas de Seleção:

	-> 2 tipos:

		-> Campo único ou  seleção multipla (2 campos separados por um "até"
		-> Botao de opções multipas (assume 1 dos valores definidos)

	Para definir exclusões ( !=, <, >) fazer duplo clique no respetivo campo.


	O Select Options necessita de 2 fases:
		
		-> 1º declarar o Select-Options
		-> 2º declarar o "Tables" no inicio do codigo para referenciar a tabela a ser utilizada.



Elementos de Texto:


	Textos de Seleção:

		->Ativar visto "Refer.Dictionary" para os campos referenciarem o nome presente no elemento de dados respetivo.


Grupos de Tipos:

	-> Funções de Dicionário de Dados exibido através de código.

	-> Para referenciar o grupo de tipos "abap" em código: "TYPE-POOLS abap".



Mensagem em SAP:

	Por exemplo (ED530)

	-> Classe: ED
	-> Identificador (Nº): 530


	Criar mensagem: (se91)

		-> 000: & & & &
		-> 001: mensagem a definir pelo programador



Sempre que houver um literal de texto num programa, tem que ter um ID associada para que possa estar no catálogo de texto e assim futuramente, 
ser traduzido.


Quando uma palavra estiver alinhada totalmente à direita no output, o comando "CONDENSE" irá colocá-la totalmente à esquerda.

SE um "CHECK" for FALSO, o loop passa imediatamente para a iteração seguinte.
SE o "CHECK" for falso e não estiver dentro de um loop, o código seguinte não é compilado e ele vai para o início deste mesmo.



//////
Rotinas
//////

Parâmetros das rotinas:
	-> 1º De leitura (USING)
	-> 2º De escrita (CHANGING)


Um parâmetro deve ser fortemente tipificado (boa prática).

MACROS são criadas no inicio do programa e vão ter visibilidade neste inteiramente.



////
Módulos de Função (se37)
////

Nomenclatura: z_xxxxx

Existem sempre em grupos de funções (se80) e nunca sozinhos.

Um modulo de funcao pode receber parametros:

	-> importação (leitura):


		-> Attributo tipo:

			-> TYPE

		-> Tipo referencia:
		
			-> tabela OU elemento de dados OU variaveis de sistema OU simplesmente vazio

		
		-> Valor proposto:

			-> valor por default que queremos que a função tenha

		-> Opcional:

			-> ao criterio do programador

		-> Transerencia p/ valor:

			->default é por referencia
			

			




			
	-> de exportação:

	
		-> Attributo tipo:

			-> TYPE

		-> Tipo referencia:
		
			-> tabela OU elemento de dados OU variaveis de sistema OU simplesmente vazio



		-> Transerencia p/ valor:

			->default é por referencia





Validacao 'IS SUPPLIED' utilizados exclusivamente em parametros opcionais (em modulos de função...)
para verificar se ele foi fornecido.





Criar dados de Teste nos ecrãs de seleção:

	-> Clicar na disqueste




Tabelas do tipo "Any" corresponde a qualquer tipo

    Dividem-se em:

	->Tabelas do Tipo Index: Cada variavel do tipo tabela é identificada pelo ID da sua linha

	     Dividem-se em 2 tipos:

		-> Standard: Tabelas normais que temos vindo a utilizar
			     Por predefinição, as tabelas STANDARD são sempre "NON-UNIQUE"

		-> Sorted: Tabelas de indice que estao permamentemente ordenas segundo um critério.

	->Tabelas do Tipo Hash: Cada linha é identificada por uma HASH; Apenas se utilizam num único tipo de contexto
				Por predefinição, as tabelas HASH são sempre "UNIQUE"



Após cada 'READ TABLE' é IMPORTANTE fazer a validação do sy-subrc, para evitar problemas.

Após cada 'READ TABLE' onde utilizamos o FIELD-SYMBOLS (ou seja, o apontador)é IMPORTANTE fazer a validação 
do sy-subrc e apenas de seguida, fazer a validação do apontador através do 'IS_ASSIGNED'.

É IMPORTANTE TRABALHAR SEMPRE COM VARIAVEIS DE TABELAS ORDENADAS, ou seja, a operação SORT tem que aparecer sempre
que fazemos operações à base de dados!



A informação das tabelas deve estar sempre ordenada dos campos da esquerda para a direita



****REVER ULTIMA PARTE DO PROGRAMA 6*****



------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------

CAPÍTULO 3 - Programação Orientada a Objetos (se24)

Na se24, as classes criadas sao globais.

Herança:

	-> Em ABAP, uma classe só tem uma Superclasse, mas pode ter várias subclasses

Classe Abstrata -  classe que não pode ser instanciada.

Classe Final - classe que não tem subclasses.

Atributo:
	-> Tipo referência : se for publico so pode ser algo da se11
		             se for privado pode ser algo da se11 ou uma tipificação local										


Metodos azuis significa que foram herdados de uma superclasse.


Criar classe globais (se24):

	->Geraçao de Instancia: Pública

	->Tipo de classe: Classe Comum (quase sempre)

	-> Final (uma vez que não está numa cadeia de herança)


	*Após iniciada*


	Características:

	
		Grupo de Tipos:

			->ABAP
	
	Atributos:

		-> Como estamos a criar a classe na SE24, os atributos têm a seguinte nomenclatura: gv_xxxx
		-> Tipo : Instance
		-> Visibilidade: Private
		-> Tipo de referencia: uma vez que é privado, pode ser algo da se11 ou uma tipificação local

	Metódos:

		-> Criar construtor
		-> Definir atributos
		-> Definir parametros do construtor e dos metodos:
			-> Ir ao nome do atributo nos "atributos", e selecionar o botao "Parametros":

				->Parametros do tipo "Returning" (GET): R_XXXX
				->Parametros do tipo "Importing" (SET'S): S_XXXX
				->Parametros do tipo "Exporting" : S_XXXX





 Criar classes locais através de código (se38):

		-> Sao apenas locais.

		-> Parametros de retorno sao passados por valor

		-> Par classe main final/main implementations


-----------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------

CAPÍTULO 4 - PROGRAMAÇÃO REPORT



APÓS O 'INSERT', OS DADOS FICAM NA MEMORIA, À ESPERA DO COMANDO ('commit work and wait') PARA SEREM GRAVADOS.

As operações à BD (insert, udpate ...) devem ser sempre protegida com um TRY CATCH.

Super classe das classes de exceção: CX_ROOT

SEMPRE q um programa termina é feito um commit implicito à BD.





BRM (ou brl) - BASE DE DADOS LOGICA QUE PEGA NOS DADOS FINANCEIROS E VAI BUSCAR OS DADOS QUE LHE DERAM ORIGEM

NA CRIAÇÃO DE UM PROGRAMA, se usarmos uma BRM, temos que a indicar aquando da sua criação.






Ecrãs de Seleção:

	-> Parameters a vazio, vai procurar dados com o determinado campo a vazio, pois corresponde a uma igualdade (=)
	-> Select options a vazio, vai buscar todos os dados existentes, pois corresponde a um IN
	-> Dropdowns apenas-se utilizam com Parameters


	
				

Listagens de saída ALV Grid:

	-> Sempre que criamos um programa ALV, é boa pratica criar uma estrutura pra suportar a nossa ALV.

	->TABELA T100- Tabela do Sistema onde estão guardados todas as mensagens da SE91
	
	-> Field Symbols é um apontador utilizado para "varrer" uma tabela que contenha dados.



Transações:

1 - criar
2 - modificar
3 - exibir


O field catalog contem as informações sobre os campos da tabela ALV.


Acrescentar icones na barra de icones do ALV:

	-> Reaproveitar a barra da SE16
	-> Encapsular em rotina
	-> Abrir SE48:   

			 Programa: Verificar no Status (programa tela) da tabela em questão
			 Status:  Verificar no Status (status) da tabela em questão

			-> Clicar no botão 'Status'e selecionar o programa de destino

Para criar uma transação para os novos programas, é necessário selecionar a opção : "Programa e tela de seleºcap"


Para as Traduções é necessário criar uma  ordem de tranposrte (se63)



----------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------

Manipulação de ficheiros locais e remotos

----------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------

BAPI's (Bussiness Aplication Interface)

nomenclatura: BAPI_XXXX

Para encontrar BAPI's, ir à se37 e escrever "BAPI_*" e pressionar F4.

Uma BAPI serve para criar, modificar ou elmininar informação de documentos.

Todas as BAPI's são módulos de função remotos por predefinicao.

Não possuem exceções.

Possuem modo de simulacao que permite ao utilizador testar.

Quando queremos modificar campos na BAPI, temos que dizer quais os valores que estamos especificamente a alterar.



___________________

ALTERNATIVA AO BAPI

___________________

BATCH INPUT - Ação (ex: aceder a transações) que é gravada e é convertida em código abap, permitindo que seja executada N vezes, mas com
parametros diferentes.

Criar um SET: (lista de dados)

		-> Transação GS01:
			->Preencher Nome da tabela destino
				->Preencher campo


Criar Batch input: (SHDB)

	->Clicar em "Nova Gravação":

		-> Preencher registo
		-> Transacao p/ a qual vamos fazer uma gravação
		-> Modo de atualizacao: Sincrono

Módulo de Função para Batch-Input à GS02 -> Z_FORMABAP_JUL2022_GS02_RJFS



----------------
----------------
XML-------------
----------------
----------------

XML trabalha bem com objetos da SE11



------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------

CAPÍTULO 5 - Programação de Diálogo 

	-> Na criação do programa, em "Atributos", o tipo é: M - Pool de Módulos.

	-> Programas de diálogo não tem start of selection nem inicialization.


Passos:

	1º - Criar tela ( 100,101...)
	2º - Preencher lista de elementos -> OK_CODE e declarar variavel global 'OK_CODE'



Todos os campos de um layout são vistos como variáveis globais.


Botoes vermelho e amarelho - TIPO DE FUNCAO (EXIT)


Os subecrãs herdam o OK_CODE do ecrã anterior.

COCKPIT = Programa de Diálogo


------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------
CAPÍTULO 6 - Formulários SMART FORMS

Para entrar num SMARTFORM, entrar SEMPRE EM MODO EXIBIÇÃO.



APÓS CRIAR TEXTOS INCLUDE (COLOCAR EM ORDEM DE TRANSPORTE):

	-> Criar texto na SO10

	-> Aceder a transacao SA38 e colocar RSTXTRAN :
			-> colocar nº tarefa e nome da transacao do texto include


