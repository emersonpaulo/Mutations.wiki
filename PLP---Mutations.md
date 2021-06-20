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


#Exemplo - https://www.cin.ufpe.br/~in1007/linguagens/Imperativa2/imperativa2.html - Arquivos compactados

293
`static final public Valor PValorBooleano() throws ParseException {`
    `trace_call("PValorBooleano");`
    `try {`
      `switch ((jj_ntk==-1)?jj_ntk():jj_ntk) {`
      `case FALSE:`
        `jj_consume_token(FALSE);`
                    `{if (true) return new ValorBooleano(false);}`
        `break;`
      `case TRUE:`
        `jj_consume_token(TRUE);`
                    `{if (true) return new ValorBooleano(true);}`
        `break;`
      `default:`
        `jj_la1[2] = jj_gen;`
        `jj_consume_token(-1);`
        `throw new ParseException();`
      `}`
    `throw new Error("Missing return statement in function");`
    `} finally {`
      `trace_return("PValorBooleano");`
    `}`
  `}`
314



#Exemplo aplicado a Mutation






***
