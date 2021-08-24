# Visão geral 

Major é uma estrutura de análise de mutação de código, dividida em duas etapas:
1. Gera e incorpora mutantes durante a compilação. Para isso, o Major fornece um mutante leve, que é integrado no Compilador Java openjdk.
2. Executa a análise de mutações reais (ou seja, efetua testes de mutação) através de um back-end de análise padrão que alarga a tarefa do JUnit Apache Ant.




# Como utilizar

Na página oficial do Major Framework, http://mutation-testing.org/, na aba downloads, está disponível a pasta com os arquivos necessários para a utilização. Os passos abaixo são para o sistema operacional Windows (10).
Passos:
1) Verifica se tem o java instalado na máquina, se não tiver, [Java download - clica aqui](https://www.java.com/pt-BR/download/ie_manual.jsp?locale=pt_BR) e faz a instalação.
2) Faça o download do arquivo Major, na data de escrita deste material a versão é 1.3.5.
3) Descompacta a pasta baixada, como sugestão, deixa em C:
4) Seguindo o documento oficial disponível na página do framework, abre o terminal e executa o comando "major$ javac -version" a saída desse comando precisa ser "javac 1.7.0-Major-v1.3.5". Nesse passo, verificamos que estamos conseguindo usar o compilador contido na pasta do framework.
4.1) Caso não tenha essa saída em seu terminal, aponte a basta major/bin no PATH das variáveis de ambiente.
4.2) Após o passo anterior, se mesmo assim não tiver a saída esperada, no terminal, usa o comando, mudando de acordo com o seu ambiente [1]:
`export PATH="/Users/username/Desktop/major-1.1.7_jre7/major/bin:$PATH"`
Ps.:
4.3) No meu ambiente foi preciso instalar o git [2] disponível em: https://git-scm.com/download/win. 

**Resultado esperado**

![Resultado esperado](https://github.com/emersonpaulo/Mutations/blob/main/MajorPassos/Passo01.PNG)



5)

# Estrutura



# Testes
Na página do framework vem disponibilizado um exemplo de código p

Utilizando o Major para o programa Banker - usado como exemplo.

![ProgramaBanker](https://github.com/emersonpaulo/Mutations/blob/main/MajorPassos/Passo05_exemploBanker.PNG)

#Arquivos de logs

Resultado da execução anterior

[https://github.com/emersonpaulo/Mutations/blob/main/MajorPassos/mutantsmutantsBankerALL.log](Logs-ALL-Banker-Mutation)

#Anexos
[1] 
[2]
[3]
[4]


# Referências
[1] https://stackoverflow.com/questions/35786509/how-to-add-major-compiler-framework
[2] https://git-scm.com/about
[3] 




