<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

# Parte 1
1. Correção exercícios aula anterior e dúvidas
1. Closures
1. Módulos externos com npm file e outro exemplo

# Parte 2
1. Teoria do síncrono
1. Callbacks
1. Promises

# Teoria do assíncrono
* arquitetura cpu 1 core, ram, devices (disco), gpu; 

* programa A 
lê ficheiro de alunos para memória e depois calcula o total
* programa P lê ficheiro de professores, carrega para memória e count. 

* A1 ler ficheiro lo demora 10s e o count demora 1s. 
* O P1 demora 5s e 1 seg (len)

* A é lançado primeiro e P milissegundos depois (apenas por definir a ordem)

* No mundo tradicional: (17 seg)
A termina primeiro e demora 11seg. Depois P executa e demora 6. No total o processamento são 17seg

* No mundo multitask: (17 seg)
Se temos multitasking podemos dar a sensação de execução simultânea. Mas na prática é ilusão, porque só existe 1 core e  no total serão igualmente 17 seg, no entanto o utilizador parece ter a sessaao que esta tudo a decorrer em simultâneo. Windows 95 ganhou fama com este pseudo-multitask. Na prática o sistema operativo, pára o A a meio, inicia o P e depois troca terminando o A, e depois retoma o P. Chama-se a isso context switching. Pois é necessário carregar para memória o programa assim como o IP (instruction pointer). Os 17seg poderão ainda ser mais porque o processo system Idle process também ocupa cpu.

* Agora a magia = xx seg?
> Como fazer neste contexto que os 17seg durem menos? 

> Qual será o valor mínimo? 

> Diria ?? seg. Como fazer isso? 

Na prática quando estamos a ler o ficheiro o que mais “tem” trabalho é o device disco e a RAM (DMA). 
O cpu é usado para fazer o cálculo. Logo o sistema operativo enquanto o processo A está a ler o ficheiro A1, pode arrancar o P1. 
E os dois executam em simultâneo. 
Ao fim de 5 seg, o sistema operativo entrega o cpu ao P1 porque está “livre”. Ao fim de 6 segundos o P1 termina. 
O A1 continua a processar e ao fim dos 10 segundos o cpu já está livre (ficou aos 6), logo entrega o cpu ao A2 e termina aos 11seg

Aos dias de hoje está mais optimizado porque processador com vários core permite paralelismo de facto!

* Como se aplica ao NodeJS?

O nodejs é um único programa single treaded. Significa que executa uma instrução de cada vez.
Como se consegue o asincronismo? Pois nas funções de IO que libertam cpu para o node executar outras tarefas. O princípio é o mesmo


<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">
