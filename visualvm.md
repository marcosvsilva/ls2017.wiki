# VisualVM

## Sobre o VisualVm

O VisualVM fornece informações detalhadas sobre aplicativos Java enquanto eles estão sendo executados na Java Virutal Machine (JVM).

As funçoes do VisualVM são várias, dentre elas, as principais são:
* Detectação e listagem automática de aplicativos Java locais e remoto.
* Monitor de uso da CPU dos aplicativos, as atividades do GC, o heap e a memória do metaspace/geração permanente, o número de classes carregadas e os threads em execução.
* Monitaramento das threads executados em um processo Java.
* Monitor de análise e desempenho das aplicações e gerenciamento de memória das mesmas.
* Visualização de snapshots de memória .hprof
* Possibilidade de salvar configurações de aplicações e ambientes em tempo de execução junto com todos os threads dumps, heap dumps e profiler snaphots em um único snapshot da aplicação, para que possa ser processado posteriormente offline.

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