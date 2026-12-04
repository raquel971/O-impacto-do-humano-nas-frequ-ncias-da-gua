# O impacto do humano nas frequências da água

> [Uma frase que descreve o objeto: «Um objeto que ___ quando ___, para ___.»]

![Fotografia principal do protótipo](media/foto-principal.jpg)

**Tripla:** [Raquel Fonseca] · [Beatriz Cordeiro] [Maria da Assunção Gonçalves] \
**Turma:** [TM]\
**Design de Inovação · Exercício Final de Computação Física · ESELx 2026/27**

---

## a) Conceito / Motivação

Um objeto que transforma as alterações provocadas na água em sons, quando o utilizador mergulha o sensor ou introduz objetos no recipiente, para o consciencializar do impacto da presença humana no ambiente aquático e fazê-lo sentir como as suas ações podem alterar o ecossistema.


## b) Referências Visuais e Técnicas

Francisca Rocha Gonçalves — Interferências no Tejo — Esta instalação explora os sons subaquáticos do rio Tejo e alerta para o impacto da atividade humana nos ecossistemas aquáticos. Retirámos desta obra a relação entre o som, a água e a poluição sonora.  [link](https://gulbenkian.pt/cam/agenda/francisca-rocha-goncalves-interferencias-no-tejo/)

Rafael Lozano-Hemmer — Pulse Tank — Uma instalação interativa que transforma os batimentos cardíacos dos participantes em ondas na água. Retirámos a ideia de transformar uma ação ou característica do utilizador numa manifestação física e sensorial na água. [link](https://www.lozano-hemmer.com/pulse_tank.php)

The Art of Listening: Under Water é uma obra de som espacial e uma faixa do álbum The Blue Beyond (lançado a 4 de agosto de 2023) da artista sonora e ecologista norueguesa Jana Winderen. Desta referência retiramos a ideia de utilizar sensores para ouvir as frequências do som na água.   [link](https://www.youtube.com/watch?v=QzLFmKw7e1E)

## c) Inputs / Outputs

### Componentes

| Componente | Quantidade | Função no projeto | Input / Output |
|------------|-----------:|-------------------|----------------|
| Arduino UNO    | 1 |     Recebe os valores do sensor e envia-os para o computador |Input/Output|
| Water Sensor   | 1 |     Deteta alterações relacionadas com a presença e o nível da água |Input|
| Speaker        | 3 |     Reproduz os sons gerados pelo computador | Output |
| Recipiente com água  | 1| Espaço onde decorre a experiência e são introduzidos os objetos | - |
| Objetos variados |vários| Provocam alterações na água durante a interação | - |
| Computador     | 1 |     Recebe os dados, interpreta-os e transforma-os em som. |Input/Output|
| Espetador      |vários|  Coloca os objetos dentro do recipiente e vê o resultado | - |


### Ligação ao computador (se existir)

| Sentido | O que circula pela porta série | Exemplo |
|---------|--------------------------------|---------|
| Computador → Speaker (output) | envia os dados do código no sketch p5.js para o speaker | o speaker transmite o som descirto no código
| Water sensor → Computador (input) | o water sensor envia dados para o computador

- **Sketch p5.js:** [link para o repositório]
- **GitHub Pages:** [link para a página]

## Esquema do circuito

meter fotografia da montagem

## d) MCU + Algoritmo

### Como funciona

A cada volta do Loop(), o Arduino verifica os valores recebidos pelo water sensor. Se o sensor estiver mais submerso na água, então o som torna-se mais agudo. Se, pelo contrário, o sensor estiver menos submerso, então o som torna-se mais grave. Se forem introduzidos objetos na água, então os valores captados podem alterar-se, provocando mudanças nas frequências sonoras. Senão, o sistema mantém o som correspondente à leitura atual do sensor.

### Calibração

O Water sensor transmite diferentes números para o main.cpp, os números vão dependendo à medida que o water sensor se mexe.

Sensor fora da água [A preencher]

Sensor parcialmente submerso [A preencher]

Sensor totalmente submerso [A preencher]

Introdução de objetos na água [A preencher]

Limiar escolhido

### Código

O código está em [`src/main.cpp`](src/main.cpp) (projeto PlatformIO) e está comentado.


## Registo do protótipo

[Fotografias do protótipo e vídeo de demonstração (máx. 60 s).]

![Protótipo em uso](media/prototipo-01.jpg)

**Vídeo:** [link para YouTube / Vimeo, ou ficheiro em `media/`]

## Processo

No início do projeto, tivemos algumas dificuldades em compreender o funcionamento dos sensores e perceber como os poderíamos aplicar na prática. Apesar de termos o conceito bem estruturado, a sua concretização revelou-se mais desafiante do que esperávamos, uma vez que nem tudo funcionava como tínhamos idealizado. Ao longo do processo, fomos experimentando e ultrapassando essas dificuldades até conseguirmos concluir o projeto. Ficámos satisfeitas com o resultado final, embora tenhamos consciência de que poderia ter sido mais desenvolvido e explorado se tivéssemos dedicado mais tempo e foco ao seu desenvolvimento.

## Uso de IA

Para o desenvolvimento do projeto, utilizamos o ChatGPT como ferramenta para resolver os problemas que fomos encontrando ao longo do processo de trabalho. O conceito e direção artística do projeto foi sempre realizado por nós.

---
