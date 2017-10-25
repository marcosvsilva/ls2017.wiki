# VisualVM

## Sobre o VisualVm

VisualVM monitora e soluciona problemas de aplicativos executados no Java 1.4+ de vários fornecedores usando várias tecnologias, incluindo jvmstat, JMX, Serviceability Agent (SA) e Attach API.

As funçoes do VisualVM são várias, dentre elas, as principais são:

* Exibir processos Java locais e remotos.
* Exibir Configuração e Ambiente do Processo.
* Monitorar o desempenho e a memória do processo.
* Visualize threads de processo.
* Profile Performance And Memory Usage.
* Take And Display Thread Dumps.
* Pegue e procure despejos de pilha.
* Analise os despejos do núcleo.
* Analisar aplicativos fora de linha.

## Teste da Ferramenta

### Software Usado

Para o usu experimental do software visualvm foi utilizado um software java simples de dois laços encadeados para contagem até um número X informado pelo usuário.
     
Podemos ver seu código fonte:
![](https://s1.postimg.org/57o9nh0nu7/codigofonte.png)

### Parâmetros para execução

O parâmetro usado para execução do software foi o maior inteiro aceito pela JVM.

![](https://s1.postimg.org/7ru4040eqn/chamada.png)
### Os resultados obtidos pelo Software visualvm após a execução do software

* Overview
![](https://s1.postimg.org/63ysewc6i7/overview.png)

* Monitor
![](https://s1.postimg.org/16qbl1z9kf/monitor.png)

* Threads
![](https://s1.postimg.org/50z340gzrz/threads.png)

* Sampler
![](https://s1.postimg.org/6p8g176uin/sampler.png)

* Profiler
![](https://s1.postimg.org/1kwrbx62f3/profiler.png)

* Heapdump
![](https://s1.postimg.org/3ufrveql67/heapdump.png)