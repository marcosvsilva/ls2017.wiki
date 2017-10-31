# Análise sonarqube

Questões a cerca da análise do sonarqube com código fonte disponível [aqui](https://github.com/SonarSource/sonar-java).

A análise foi realizada pela própria ferramenta sonarqube com a análise disponível [aqui](https://next.sonarqube.com/sonarqube/dashboard?id=org.sonarsource.java%3Ajava).

Toda análise foi realizada no branch master do repositório.

## Questões

* Esse projeto cujo link foi fornecido possui quantas linhas de código?

  A ferramenta possui 65.729 linhas de código.

* Quantos “bugs” conhecidos?

  A ferramenta não possui nenhum Bug conhecido.

* Há “code smells”?

  A ferramenta possui 184 "code smells".

* Quantos testes fazem parte do projeto?

  A ferramenta possui 2.322 casos de teste.

* Há muito código duplicado?

  A ferramenta possui 61 blocos de código duplicados, totalizando 1.433 linhas de código duplicados. Comparado a quantidade de linhas de código total que é de 65.729, a quantidade de código duplicado representa 2.18% do projeto sonarqube, portanto é um valor aceitável comparado ao montante mas que pode ser melhorado.

* Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.

  As classes [DivisionByZeroCheck.java](https://github.com/SonarSource/sonar-java/blob/57248943e38781d1d94f907465ed64ed25052809/java-frontend/src/main/java/org/sonar/java/se/checks/DivisionByZeroCheck.java) e a classe [ObjectConstraint.java](https://github.com/SonarSource/sonar-java/blob/32faf88f4cbe133f84ddf39e93fbdae2980829dd/java-frontend/src/main/java/org/sonar/java/se/constraint/ObjectConstraint.java) possui códigos duplicados nas funções:
  
  * valueAsString();
  * isValidWith(@Nullable Constraint constraint);
  * copyOver(RelationalSymbolicValue.Kind kind);
  
  Uma solução para esta replicação séria a criação de uma classe biblioteca que contemplaria a dependência destas funções, e onde estas fossem de uso necessário, seriam importadas como dependência e usada de somente uma classe.

* Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?

  A classe com maior percentual de cobertura dos testes ainda inferior a 100% e a classe [BytecodeCFGBuilder.java](https://github.com/SonarSource/sonar-java/blob/7d4a3d8ec8037b727d1f7f59d0d4d05fb2248f85/java-frontend/src/main/java/org/sonar/java/bytecode/cfg/BytecodeCFGBuilder.java) com uma cobertura de 99%.