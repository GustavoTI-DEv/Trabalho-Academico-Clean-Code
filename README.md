# Código Limpo — Resumo sobre os Capítulos 2, 4 e 5

> **Livro:** Código Limpo: Habilidades Práticas do Agile Software  
> **Autor:** Robert C. Martin (Uncle Bob)  
> **Disciplina:** [Sistemas de Informação]
> **Nome:** Gustavo Magnus Correa

---

Quando a gente começa a programar, o maior objetivo é fazer o código funcionar. Passar nos testes, rodar sem erro, entregar no prazo. Mas existe uma pergunta que muita gente só começa a fazer depois de um tempo: *e se outra pessoa precisar ler esse código?*

É exatamente sobre isso que Robert C. Martin, o famoso "Uncle Bob", escreve em **Código Limpo**. O livro não ensina a programar — ele ensina a escrever código que outras pessoas (e você mesmo, seis meses depois) consigam entender sem sofrimento. Os três capítulos resumidos aqui tratam de três pilares desse cuidado: como **nomear** as coisas, quando (não) **comentar**, e como **formatar** o código para que ele se leia quase como um texto.

---

## Capítulo 2 — Nomes Significativos

Esse capítulo começa com uma ideia simples, mas que bate fundo: nós nomeamos coisas o tempo todo quando programamos. Variáveis, funções, classes, arquivos — tudo tem um nome. E se a gente faz isso tantas vezes, faz sentido fazer bem feito.

### O nome deve responder perguntas

Uncle Bob diz que um bom nome deve responder três perguntas sem precisar de comentário nenhum: *por que existe, o que faz e como é usado.* Se o nome não consegue fazer isso sozinho, ele falhou.

O exemplo clássico do livro é este:

```java
int d; // tempo decorrido em dias
```

Aqui, o programador usou `d` e precisou de um comentário para explicar o que é. Isso é um sinal de que o nome foi mal escolhido. A solução é simplesmente colocar a informação no próprio nome:

```java
int elapsedTimeInDays;
int daysSinceCreation;
int fileAgeInDays;
```

Perceba que nenhuma dessas variáveis precisa de comentário. O nome já conta a história toda. Parece óbvio quando a gente vê assim, mas na prática é muito comum encontrar variáveis como `x`, `tmp`, `data` ou `aux` em código de produção — e elas causam confusão real quando alguém precisa dar manutenção.

### Nomes que enganam são piores que nomes ruins

Um nome que confunde é mais perigoso do que um nome genérico. Chamar uma coleção de contas de `accountList` quando ela não é tecnicamente um `List` pode fazer outro desenvolvedor assumir métodos que não existem — e isso vira bug.

Da mesma forma, funções com nomes quase idênticos criam dúvida na hora de usar:

```java
getActiveAccount();
getActiveAccounts();
getActiveAccountInfo();
```

Olhando assim, qual das três você chamaria? Sem ler a implementação de cada uma, é impossível saber. Isso representa tempo perdido e risco de erro.

### Nomes pronunciáveis e pesquisáveis

Pode parecer detalhe, mas importa: nomes que não dá para falar em voz alta dificultam conversas em equipe. Se alguém precisar discutir o código numa reunião e travar num nome impronunciável, a comunicação fica prejudicada.

Além disso, nomes de uma letra só ou números soltos são praticamente impossíveis de encontrar com busca. Localizar a variável `e` num arquivo de 300 linhas é uma missão. Já `elapsedTime` aparece direto.

### Evitar prefixos desnecessários

Uma prática antiga era prefixar variáveis com seu tipo: `strNome`, `iContador`, `m_descricao`. Em linguagens modernas com IDEs inteligentes, isso é mais ruído do que ajuda — a ferramenta já mostra o tipo, o compilador já avisa sobre erros. O prefixo só polui o nome.

### Convenções que ajudam na prática

Uma orientação simples do livro que facilita muito na hora de criar nomes:

- **Classes** → substantivos: `Customer`, `OrderProcessor`, `ReportGenerator`
- **Métodos** → verbos: `save()`, `deletePage()`, `calculateTotal()`
- **Booleanos** → prefixos `is`, `has` ou `can`: `isLoaded`, `hasPermission`, `canDelete`

Seguir essas convenções cria consistência e torna o código previsível. Quando alguém vê `isValid()`, já sabe que vai retornar verdadeiro ou falso — sem precisar abrir a implementação.

---

## Capítulo 4 — Comentários

Esse é o capítulo mais provocador do livro. Uncle Bob abre com uma afirmação que vai contra o que muita gente aprendeu: **comentários são, no máximo, um mal necessário.**

A ideia central é que toda vez que você escreve um comentário, está de certa forma admitindo que não conseguiu se expressar bem pelo próprio código. Em vez de comentar, o ideal é reescrever até que o código fale por si mesmo.

Claro, isso não significa que comentários nunca são válidos. O capítulo divide bem os casos.

### Quando comentários fazem sentido

**Comentários legais** são os mais óbvios: copyright, licença de uso, informações de autoria. Necessários por razões legais ou corporativas, não há como evitar.

**Explicação de intenção** é outro caso legítimo. Às vezes o código faz algo que funciona, mas a *razão* da escolha não é evidente. Um comentário explicando o raciocínio por trás de uma decisão de design pode poupar horas de confusão para quem vier depois.

**Alertas de consequências** também têm seu lugar:
```java
// Não execute sem ter muito tempo disponível — este teste processa arquivos enormes
public void testWithReallyBigFile() { ... }
```

**TODOs** são aceitos como marcadores temporários de trabalho pendente, desde que sejam revisados e removidos com frequência. Um código cheio de TODOs antigos é sinal de descuido.

**Javadocs em APIs públicas** são indispensáveis. Quem já usou a documentação da biblioteca padrão do Java sabe o valor disso — sem ela, seria muito difícil usar os recursos disponíveis.

### Quando comentários fazem mal

A maior parte do capítulo trata dos comentários ruins, que infelizmente são a maioria do que existe na prática.

**Comentários redundantes** repetem o que o código já diz, sem acrescentar nada:

```java
// Retorna o dia do mês em que o funcionário é pago
int getPayDay() { ... }
```

O nome do método já diz exatamente isso. O comentário dobra o trabalho de leitura sem agregar nenhuma informação nova.

**Comentários desatualizados** são os mais perigosos. O código muda, o comentário não — e aí ele começa a mentir. Um comentário que descreve o comportamento antigo de uma função é pior do que nenhum comentário, porque confunde ativamente quem está lendo.

**Código comentado** é uma das práticas mais nocivas:

```java
// List<Account> accounts = getActiveAccounts();
// accounts.forEach(a -> processAccount(a));
```

Esse tipo de bloco se acumula com o tempo. Ninguém sabe se pode apagar, se vai ser usado de novo, ou por que foi desativado. A solução é simples: **use controle de versão**. O Git guarda o histórico — se precisar recuperar o código, ele está lá. Código comentado deve ser deletado.

A mensagem do capítulo pode ser resumida assim: em vez de escrever um comentário explicando um código confuso, dedique esse esforço a tornar o código mais claro. O resultado é melhor para todo mundo.

---

## Capítulo 5 — Formatação

A primeira coisa que Uncle Bob deixa clara nesse capítulo é que formatação não é sobre preferência estética — é sobre **comunicação**. Um código bem formatado transmite cuidado e profissionalismo. Um código sem formatação consistente transmite descaso, mesmo que a lógica esteja correta.

### A metáfora do jornal

Para explicar como um arquivo de código deveria ser organizado, o livro usa uma comparação com um artigo de jornal. Quando você lê uma notícia, a manchete te diz se vale a pena continuar. O primeiro parágrafo dá o contexto geral. Os detalhes aparecem progressivamente conforme você avança.

Um arquivo de código deveria funcionar da mesma forma:
- O **nome do arquivo** é a manchete — precisa dizer, em poucas palavras, o que aquele módulo faz
- As **primeiras linhas** apresentam os conceitos de mais alto nível
- **Conforme você desce**, os detalhes de implementação aparecem

Isso orienta o leitor e evita que ele precise varrer o arquivo inteiro só para entender do que se trata.

### Espaçamento vertical — separar para clarear

Linhas em branco parecem triviais, mas têm um papel visual importante: elas separam conceitos. Cada linha em branco é um sinal dizendo *"aqui termina um pensamento, aqui começa outro"*. Remover essas separações deixa o código denso e cansativo de escanear.

Por outro lado, linhas de código que têm relação estreita devem ficar juntas, sem espaços desnecessários entre elas. Comentários inúteis entre declarações relacionadas quebram esse agrupamento visual e forçam o olho a trabalhar mais do que deveria.

### Funções próximas de quem as chama

Uma orientação prática muito útil: se uma função chama outra, elas devem ficar próximas no arquivo. E, quando possível, a função que chama deve aparecer **acima** da que é chamada. Isso cria um fluxo de leitura natural de cima para baixo, como uma narrativa.

Quando funções relacionadas ficam espalhadas pelo arquivo, o leitor precisa ficar pulando entre seções para montar o quebra-cabeça na cabeça. Isso cansa e aumenta a chance de erros de interpretação.

### Formatação horizontal — clareza dentro da linha

O comprimento das linhas também importa. Linhas muito longas forçam o scroll horizontal e dificultam a leitura. O livro recomenda manter entre 80 e 120 caracteres como referência.

O uso de espaços dentro da linha também comunica relacionamentos. Colocar espaço ao redor de operadores deixa as expressões mais legíveis:

```java
int total = quantity * unitPrice;
return (-b + Math.sqrt(determinant)) / (2 * a);
```

E sobre endentação: nunca colapse um bloco em uma única linha para "economizar espaço". O ganho visual é mínimo e o prejuízo na legibilidade é real:

```java
// Ruim — parece menor, mas é mais difícil de ler e modificar depois
if (isValid) processOrder();

// Bom — claro, consistente, fácil de expandir
if (isValid) {
    processOrder();
}
```

### A regra de equipe

Cada programador tem suas preferências. Mas quando se trabalha em projeto com outras pessoas, as preferências individuais cedem ao padrão acordado pela equipe. O mais importante é que o código pareça ter sido escrito por uma única pessoa — isso transmite coerência e facilita muito a manutenção.

Uncle Bob conta que, quando entrou no projeto FitNesse, a equipe dedicou cerca de 10 minutos para decidir o estilo de formatação que todos seguiriam. O estilo escolhido não era o favorito de ninguém em particular — era o estilo da equipe. E todos seguiram.

---

## Conclusão

Os três capítulos se conectam em torno de uma ideia central: **código é escrito para ser lido por pessoas, não apenas executado por máquinas.**

Nomes bem escolhidos eliminam a necessidade de comentários. Comentários bem usados — e evitados quando possível — mantêm o código honesto. Formatação consistente reduz o esforço de leitura e transmite profissionalismo.

Uncle Bob resume bem esse pensamento ao longo do livro: escrever código limpo é um ato de respeito — com quem vai ler depois, com a equipe e consigo mesmo. A funcionalidade que existe hoje vai mudar. O que vai durar é a qualidade com que o código foi escrito.

Aplicar esses princípios não exige ferramentas sofisticadas nem anos de experiência. Exige atenção, revisão e a disposição de escrever um pouco mais devagar para que a leitura, depois, seja muito mais rápida.

---

*Resumo elaborado com base na leitura dos capítulos 2, 4 e 5 de **Código Limpo: Habilidades Práticas do Agile Software**, de Robert C. Martin — Alta Books.*
