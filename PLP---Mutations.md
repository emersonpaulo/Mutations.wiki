# Testes de Mutação em testes unitários na Linguagem Imperativa1 

## O que são testes de Mutação?

“Os testes de mutação são feitos para avaliar a qualidade da suíte de casos de testes automatizados. A ideia principal é modificar, ou melhor, mutar uma pequena parte de código a ser testado e verificar se o teste automatizado irá detectar esta mutação. Caso não detecte, isso demonstrará que o teste automatizado não acompanha a complexidade do código e está com uma cobertura ruim, podendo deixar outros aspectos sem teste.” ([referencia](https://www.primecontrol.com.br/o-que-sao-testes-de-mutantes/#:~:text=Os%20testes%20de%20mutante%20s%C3%A3o,automatizado%20ir%C3%A1%20detectar%20esta%20muta%C3%A7%C3%A3o.))


## Paradigmas de Linguagem de Programação Imperativa - Projeto

linguagem Imperativa2: Estende a Linguagem Imperativa 1 com procedimentos parametrizados e recursivos
* O corpo de um procedimento é um comando e a chamada de um procedimento idem
* O contexto também é estendido com um mapeamento de identificadores (nomes de procedimentos) em definições de procedimentos
* Procedimentos não possuem status de valor
* Um programa é um comando

### Projeto

* Apresentação: https://docs.google.com/presentation/d/1A0Oz311jgRxmkyJjk7zCp0rNJxyaAZgzCv9edka_qDQ/edit?usp=sharing
(restrito ao domínio @cin.ufpe.br)

* Desenvolvimento: Emerson Paulo Soares de Souza (epss@cin.ufpe.br / github.com/emersonpaulo) | Matheus Barbosa de Oliveira (mbo2@cin.ufpe.br/github.com/barbosamaatheus)

### Objetivo 

1. Unificar dois projetos (1) [Testes Unitários na LI & 001](https://github.com/vitormf/PLP/wiki) e (2) [Mutations Tests](https://github.com/vitoriapena/PLP), ambos desenvolvidos no semestre 2021.1 no Curso de Paradigmas de Linguagem de Programação.

2. Desenvolver Mutação nos operadores já utilizados e desenvolvidos nos projetos anteriores.

### Parse de operadores implementado
```
TOKEN : /* OPERATORS */
{
  < ATTRIB: ":=" >
| < ASSIGN: "=" >
| < GT: ">" >
| < LT: "<" >
| < BANG: "!" >
| < TILDE: "~" >
| < HOOK: "?" >
| < COLON: ":" >
| < EQ: "==" >
| < LE: "<=" >
| < GE: ">=" >
| < NE: "!=" >
| < SC_OR: "||" >
| < SC_AND: "&&" >
| < CONCAT: "++" >
| < PLUS: "+" >
| < MINUS: "-" >
| < STAR: "*" >
| < SLASH: "/" >
| < BIT_AND: "&" >
| < BIT_OR: "|" >
| < XOR: "^" >
| < REM: "%" >
}
```

### Operadores Implementados para Mutação
```
1. "+"  <> "-"
2. "and" <> "or"
3. "<" <> ">"
4. "<=" <> ">="
```



## LI2
### BNF Atual
```
Programa ::= Comando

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

ListaExpressao ::= Expressao | Expressao, ListaExpressao
```
Novas Features implementadas no projeto anterior: [BNF Testes Unitarios](https://github.com/vitormf/PLP/blob/li2-unit-test/Imperativa2/FONTES.md)

### BNF atualizada

```
ExpBinaria ::= Expressao "+" Expressao

    | Expressao "<" Expressao

    | Expressao ">" Expressao

    | Expressao "<=" Expressao

    | Expressao "=>" Expressao

```

### Palavras chaves LI2:
```
* "test" -> Declara uma função de teste
* "test_setup" -> Declara uma função que é executada antes cada teste 
* "test_teardown" -> Declara uma função que é executada após cada teste
* "assert_true" -> Asserção unária positiva de valor booleano
* "assert_false" -> Asserção unária negativa de valor booleano
* "assert" -> Asserção binária de demais valores
```
### Sintaxe LI2
```
{
    var a = 0,
    var b = 0,

    test_setup() {
        a := 1;
        b := 2
    },

    test testA() {
        a := a + a;
        b := b + b;
        assert(2, a);
        assert(4, b)
    },

    test testB() {
        a := a + b;
        b := a - b;
        assert_true(a == 3);
        assert_false(b == 3);
        assert(a, b) // failure
    },

    test_teardown() {
        a := 0;
        b := 0
    };

    skip
}
```
### Output LI2

#### Sem Mutante:
```
sintaxe verificada com sucesso!

testA : sucesso  
testB : FALHOU - Esperava "3" mas era "1"  
```
![TestarSemMutante](https://github.com/emersonpaulo/Mutations/blob/main/Imperativa2_testar.png)


#### Com Mutante:
```
sintaxe verificada com sucesso!

testA com mutante : FALHOU - Esperava "2" mas era "0"  
testB com mutante : FALHOU - Esperava "true" mas era "false"  
```

![MutarCodigo](https://github.com/emersonpaulo/Mutations/blob/main/Mutar.png)


### Links para o repositório
* [Imperativa2](https://github.com/barbosamaatheus/PLP/tree/master/Imperativa2)



