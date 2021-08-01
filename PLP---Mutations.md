# Mutations Tests
Introdução

O critério Análise de Mutantes tem sido investigado por diversos pesquisadores sob diferentes aspectos, principalmente devido a sua flexibilidade para ser aplicado em diversos artefatos de software. O critério utiliza um conjunto de programas ligeiramente modificados (mutantes) obtidos a partir de determinado programa P para avaliar o quanto um conjunto de casos de teste T é adequado para o teste de P. 
O objetivo é determinar um conjunto de casos de teste que consiga revelar, por meio da execução de P, as diferenças de comportamento existentes entre P e seus mutantes (DeMillo, 1978).

A primeira etapa do teste de mutação é a geração de mutantes a partir dos operadores de mutação selecionados. 
Após esta etapa, um conjunto inicial de casos de teste deve ser executado contra o paradigma original e caso as saídas geradas estejam de acordo com as saídas esperadas, esse conjunto de casos de teste é executado contra os programas mutantes. Após a execução dos programas mutantes com os casos de teste e identificação dos mutantes mortos, os mutantes sobreviventes devem ser analisados. 
Durante essa análise duas situações são possíveis: caso seja identificado um mutante equivalente, o mesmo deve ser marcado e o escore de mutação atualizado. Caso contrário novos casos de teste devem ser construídos para evidenciar as diferenças entre o mutante e o programa original. 
Uma outra característica que encarece a aplicação do critério Análise de Mutantes é na identificação de mutantes equivalentes. Um mutante equivalente é um programa que gera as mesmas saídas que o programa original para qualquer valor pertencente ao domínio de entrada aceito pelo programa. A determinação de programas equivalentes é indecidível e precisa ser feita manualmente pelo testador. 

Teste de unidade - Concentra os testes na menor unidade do projeto de software. O objetivo nesta fase é de encontrar erros de lógica e de implementação em cada módulo do software separadamente. Durante os testes de unidade muitas vezes métodos, procedimentos ou funções precisam ser invocados. Quando esses componentes não estão completamente implementados faz-se necessário o uso de drivers e stubs. 
Driver é uma unidade responsável por executar a unidade testada, invocando-a com os parâmetros adequados e coletando os resultados. 
Stubs são unidades que simulam o comportamento de uma unidade na qual a unidade testada precisa invocar. A menor unidade de um programa pode variar de acordo com o paradigma. 




# Liguagem Imperativa
O paradigma imperativo está baseado na idéia de um estado que sofre modificações durante a computação. O estado é representado por um conjunto de associações de identificadores (variáveis globais e locais ativas do programa) em valores. A diferença fundamental com relação ao paradigma funcional é que esta associação é dinâmica, sendo constantemente modificada durante a execução de um programa. As linguagens imperativas oferecem uma variedade de comandos cuja execução envolve aspectos de controle, mas essencialmente modificação do estado do programa.


O elemento central de um programa imperativo é o comando, que pode ser primitivo (como atribuição, leitura e escrita) ou composto, como seqüência, condicional e iteração. Um importante mecanismo de estruturação das linguagens imperativas é o procedimento, que, como uma função, pode ser parametrizado, mas tem como corpo um comando, ao invés de uma expressão. Em geral, um programa em uma linguagem imperativa deixa de ser uma expressão e passa a ser um comando. 




# Linguagem Imperativa 2
Estende a Linguagem Imperativa 1 com procedimentos parametrizados e recursivos.
O corpo de um procedimento é um comando e a chamada de um procedimento idem
O contexto também é estendido com:
um mapeamento de identificadores (nomes de procedimentos) em definições de procedimentos
Procedimentos não possuem status de valor
Um programa é um comando

**Fontes**

`Programa ::= Comando

Comando ::= Atribuicao

| ComandoDeclaracao

| While

| IfThenElse

| IO

| Comando ";" Comando

| Skip

| ChamadaProcedimento

Skip ::=

Atribuicao ::= Id ":=" Expressao

Expressao ::= Valor | ExpUnaria | ExpBinaria | Id

Valor ::= ValorConcreto

ValorConcreto ::= ValorInteiro | ValorBooleano | ValorString

ExpUnaria ::= "-" Expressao | "not" Expressao | "length" Expressao

ExpBinaria ::= Expressao "+" Expressao

| Expressao "-" Expressao

| Expressao "and" Expressao

| Expressao "or" Expressao

| Expressao "==" Expressao

| Expressao "++" Expressao

ComandoDeclaracao :: = "{" Declaracao ";" Comando "}"

Declaracao ::= DeclaracaoVariavel

| DeclaracaoProcedimento

| DeclaracaoComposta

DeclaracaoVariavel ::= "var" Id "=" Expressao 

DeclaracaoComposta ::= Declaracao "," Declaracao

DeclaracaoProcedimento ::= "proc" Id "(" [ ListaDeclaracaoParametro ] ")" "{" Comando "}"

ListaDeclaracaoParametro ::= Tipo Id | Tipo Id "," ListaDeclaracaoParametro

Tipo ::= "string" | "int" | "boolean"

While ::= "while" Expressao "do" Comando

IfThenElse ::= "if" Expressao "then" Comando "else" Comando

IO ::= "write" "(" Expressao ")" | "read" "(" Id ")"

ChamadaProcedimento ::= "call" Id "(" [ ListaExpressao ] ")" 

ListaExpressao ::= Expressao | Expressao, ListaExpressao`


# Alterações do projeto


Importação de _ExpMaiorQue_ e _ExpMenorQue_ da linguagem **Funcional3**:
Funcional3/src/lf3/plp/functional3/expression/ExpMaiorQue.java
Funcional3/src/lf3/plp/functional3/expression/ExpMenorQue.java


public class ExpMaiorQue extends ExpBinaria {
	public ExpMaiorQue(Expressao esq, Expressao dir) {
		super(esq, dir, ">");
	}

	public Valor avaliar(AmbienteExecucao amb) throws VariavelNaoDeclaradaException, VariavelJaDeclaradaException {
		return new ValorBooleano(
			((ValorInteiro) getEsq().avaliar(amb)).valor() >
			((ValorInteiro) getDir().avaliar(amb)).valor() );
	}
	
	protected boolean checaTipoElementoTerminal(AmbienteCompilacao ambiente)
			throws VariavelNaoDeclaradaException, VariavelJaDeclaradaException {
		return (getEsq().getTipo(ambiente).eInteiro() && getDir().getTipo(ambiente).eInteiro());
	}

	public Tipo getTipo(AmbienteCompilacao ambiente) {
		return TipoPrimitivo.BOOLEANO;
	}
	
	public ExpMaiorQue clone() {
		return new ExpMaiorQue(this.esq.clone(), this.dir.clone());
	}
}

Novo Path:

Imperativa2/src/li2/plp/expressions2/expression/ExpMaiorQue.java
Imperativa2/src/li2/plp/expressions2/expression/ExpMenorQue.java



Atualização do Parser para reconhecer as novas expressões:
PExpMaiorQue()
PExpMenorQue()
Imperativa2/src/li2/plp/imperative2/parser/Imperative2.jj


´´´ExpMaiorQue PExpMaiorQue() :
{
	Expressao esq;
	Expressao dir;
}
{
	esq = PExpPrimaria()
	<GT>
	dir = PExpressao()
	{return new ExpMaiorQue(esq, dir);}
}

ExpMenorQue PExpMenorQue() :
{
	Expressao esq;
	Expressao dir;
}
{
	esq = PExpPrimaria()
	<LT>
	dir = PExpressao()
	{return new ExpMenorQue(esq, dir);}
}


No Applet/src/applet/InterpretadorPLP.java: Aumento da janela do applet, adicionando o botão de **mutar** que chama o método mutarCodigo. 
(Feito baseado no botão executar)

- Em Applet/src/applet/MultiInterpretador.java

No **mutarCodigo** já pode ser tratado o _sourceCode_ e a _listaEntrada_ e fazer a mutação ali mesmo, nessa implementação. 
Depois de tratar o sourceCode é possível mostrar na parte de mensagens, com um messageBoard.append(sourceCode);

Trabalhos futuros
- Em Applet/src/applet/MultiInterpretador.java está definido o método **mutarCodigo**. Ele recebe o código e a lista de entrada como Strings. 
A partir daqui é que iria entrar no contexto da classe Programa que chamaria a Interface Comando e daí teria que escrever o método de mutate nas classes que implementam Comando.


![Execução](https://github.com/emersonpaulo/Mutations/blob/main/tela%20sistema.jpeg)


Código completo do projeto, com as alterações desenvolvidas por Vitória Pena (vmpm@cin.ufpe.br), disponível em: [Projeto PLP](https://github.com/vitoriapena/PLP)


```Exemplo - escreveRecursivo

{ var b = 3,
  proc escreveRecursivo (int a) {
      if {(a > 2)} then {
        var x = 0; x := a - 1;
        write ("Olá");
        call escreveRecursivo(x)
      } else skip
  };
  call escreveRecursivo(b)




