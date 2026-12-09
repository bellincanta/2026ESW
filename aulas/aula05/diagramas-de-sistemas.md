# Diagramas de Sistemas

## Sumário

1. [Diagramas de sistemas](#1-diagramas-de-sistemas)
2. [Diagrama de classes](#2-diagrama-de-classes)
3. [Relacionamentos](#3-relacionamentos)
4. [Associação simples](#4-associação-simples)
5. [Agregação e composição](#5-agregação-e-composição)
6. [Generalização (herança)](#6-generalização-herança)
7. [Construindo o diagrama de classes](#7-construindo-o-diagrama-de-classes)
8. [Diagrama de sequência](#8-diagrama-de-sequência)
9. [Diagrama de máquina de estados](#9-diagrama-de-máquina-de-estados)
10. [Diagrama de atividades](#10-diagrama-de-atividades)
11. [Boas práticas e erros comuns](#11-boas-práticas-e-erros-comuns)
12. [Referências](#referências)

---

## 1. Diagramas de sistemas

A **modelagem de sistemas** é o processo de elaboração de **modelos abstratos** de um sistema, normalmente representados por meio de **diagramas**. Cada modelo apresenta uma **visão ou perspectiva diferente** do sistema (SOMMERVILLE, 2018).

> **Para pensar:** assim como arquitetos elaboram **plantas** para orientar a construção de um edifício, engenheiros de software criam **diagramas UML** para orientar os desenvolvedores na construção do software. A planta elétrica e a planta hidráulica descrevem o *mesmo* prédio sob perspectivas diferentes — o mesmo vale para os diagramas.

### 1.1 Diagramas estudados nesta aula

Na aula anterior estudamos o **diagrama de casos de uso**. Agora vamos completar os "cinco diagramas mais usados" (ERICKSON; SIAU, 2007):

| Diagrama | Categoria UML | Perspectiva | Responde à pergunta |
|---|---|---|---|
| **Classes** | Estrutura | Estrutural | *Quais objetos existem e como se relacionam?* |
| **Sequência** | Comportamento (interação) | De interação | *Quem troca mensagens com quem, e em que ordem?* |
| **Máquina de estados** | Comportamento | Comportamental (dirigida a eventos) | *Como o sistema reage a eventos?* |
| **Atividades** | Comportamento | Comportamental (dirigida a dados/fluxo) | *Qual a sequência de ações de um processo?* |

---

## 2. Diagrama de classes

O **diagrama de classes** é o diagrama **mais utilizado** da UML.

- Define a **estrutura das classes** identificadas para o sistema, mostrando os **atributos** e **métodos** de cada uma;
- Estabelece **como as classes se relacionam** e trocam informações entre si.

### 2.1 Notação de uma classe

Uma classe é desenhada como um retângulo dividido em **três compartimentos**:

| Compartimento | Conteúdo | Representa |
|---|---|---|
| 1º | **Nome da classe** | — |
| 2º | **Atributos** | O **estado** do objeto |
| 3º | **Métodos** (operações) | O **comportamento** do objeto |

![Notação de classe: NomeDaClasse, - atributo: tipo, + metodo(): retorno](imagens/01-notacao-classe.png)

*Figura 1 — Notação de uma classe.*

> **Complemento — convenções de nome:** o nome da classe é um **substantivo no singular**, em *PascalCase* (`Paciente`, `PedidoExame`). Atributos e métodos usam *camelCase* (`dataNascimento`, `calcularTotal()`).

### 2.2 Visibilidade

A visibilidade de atributos e métodos é indicada por um símbolo antes do nome:

| Símbolo | Visibilidade | Quem pode acessar |
|---|---|---|
| `+` | **Pública** | Qualquer classe |
| `-` | **Privada** | Somente a própria classe |
| `#` | **Protegida** | A própria classe e suas **subclasses** |
| `~` | **Pacote** | Classes do mesmo pacote |

> **Complemento:** a visibilidade **de pacote (`~`)** não aparecia nos slides, mas faz parte da UML e corresponde ao acesso *default* do Java. Atenção também: em Java, `protected` permite acesso às subclasses **e** às classes do mesmo pacote — um pouco mais amplo que o `#` da UML.

### 2.3 Sintaxe de atributos e métodos

```
visibilidade nome : Tipo                      → atributo
visibilidade nome(parâmetros) : TipoRetorno   → método
```

![Classe Carro com atributos privados placa e numChassi e métodos públicos acelerar e frear](imagens/02-classe-carro.png)

*Figura 2 — Classe `Carro`: atributos privados (`-`) e métodos públicos (`+`).*

> **Dica:** por padrão, **atributos são privados** e acessados por métodos públicos (*encapsulamento*). Atributos públicos devem ser exceção.

---

## 3. Relacionamentos

Classes **não trabalham sozinhas**: elas **colaboram** umas com as outras por meio de relacionamentos. São esses relacionamentos que permitem aos objetos **trocar mensagens** e, juntos, produzir as funcionalidades do sistema.

### 3.1 Tipos de relacionamento

| Tipo | Entre | Leitura | Exemplo |
|---|---|---|---|
| **Associação** | objetos | "usa" | Pessoa **usa um** Carro |
| **Agregação** | objetos | "é parte de" | Atleta **é parte de** um Time |
| **Composição** | objetos | "é parte essencial de" | Item **é parte essencial de** um Pedido |
| **Generalização** | classes | "é um" | Cachorro **é um** Mamífero |

### 3.2 Características de um relacionamento

| Característica | Descrição |
|---|---|
| **Nome** | Descrição do relacionamento — usualmente um **verbo** (*leciona, possui, escreve*) |
| **Navegabilidade** | Indicada por uma **seta** na extremidade; pode ser **uni** ou **bidirecional** |
| **Multiplicidade** | Quantos objetos participam de cada lado: `0..1`, `0..*`, `1`, `1..*`, `2..7` |
| **Tipo** | Associação simples, agregação, composição ou generalização |

### 3.3 Nomeando associações

- Uma associação **pode ser nomeada**;
- O nome é um **rótulo** colocado ao longo da linha;
- Usualmente é um **verbo** ou **frase verbal**.

![Associação "Leciona para" entre Professor e Aluno](imagens/03-associacao-nomeada.png)

*Figura 3 — Associação nomeada: "Professor leciona para Aluno".*

> **Complemento:** para indicar o **sentido de leitura** do nome, a UML usa um pequeno **triângulo preenchido** (▶) junto ao rótulo — e não a seta de navegabilidade na ponta da linha. Na Figura 3, a seta na extremidade indica *navegabilidade* (Professor conhece Aluno), que é outra coisa.

### 3.4 Multiplicidade

**Multiplicidade** é o número de instâncias de uma classe que se relacionam com **uma** instância da outra classe. Para cada associação há **duas decisões**, uma para cada lado.

| Notação | Significado |
|---|---|
| `*` | Muitos (equivale a `0..*`) |
| `0..*` | Zero ou mais |
| `1` | Exatamente um |
| `1..*` | Um ou mais |
| `0..1` | Zero ou um |
| `2..7` | Faixa especificada (entre 2 e 7) |
| `m, n` | m ou n |

**Como ler:** a multiplicidade fica **do lado oposto** de quem "pergunta". Na Figura 6, lê-se: *"uma Estante guarda **muitos** (`*`) Livros"* e *"um Livro é guardado por **uma** (`1`) Estante"*.

![Pessoa escreve Livro, com * dos dois lados](imagens/04-multiplicidade-pessoa-livro.png)

*Figura 4 — Uma pessoa escreve vários livros; um livro é escrito por várias pessoas.*

![Pessoa 1..* — 0..* Armario](imagens/05-multiplicidade-pessoa-armario.png)

*Figura 5 — Um armário pertence a uma ou mais pessoas; uma pessoa tem zero ou mais armários.*

![Estante 1 guarda * Livro](imagens/06-multiplicidade-estante-livro.png)

*Figura 6 — Uma estante guarda vários livros; cada livro está em uma estante.*

### 3.5 Navegabilidade

A seta indica **qual classe conhece a outra** (quem guarda a referência).

![ConjuntoEmprestimos 0..* → 0..* Emprestimo](imagens/13-navegabilidade-emprestimos-0n.png)

![ConjuntoEmprestimos 0..1 → 0..* Emprestimo](imagens/14-navegabilidade-emprestimos-01.png)

*Figuras 7 e 8 — Navegabilidade de `ConjuntoEmprestimos` para `Emprestimo`, com multiplicidades diferentes.*

- Na **Figura 7**, um empréstimo pode estar em **vários** conjuntos (`0..*`);
- Na **Figura 8**, um empréstimo está em **no máximo um** conjunto (`0..1`);
- Em ambas, `ConjuntoEmprestimos` conhece seus empréstimos, mas `Emprestimo` **não** conhece o conjunto.

> **Dica:** a navegabilidade é decisão de **projeto**. Na fase de **análise**, é comum desenhar associações sem setas e decidir a direção depois.

---

## 4. Associação simples

Segundo Melo (2004), a **associação** é um relacionamento que conecta duas ou mais classes, demonstrando a **colaboração** entre suas instâncias.

- É a forma **mais fraca** de relacionamento: as classes participantes são **independentes**;
- Pode envolver **duas ou mais** classes;
- Representa relacionamentos do tipo **"usa"** — ex.: uma pessoa *usa um* carro.

**Notação:** uma **linha** conectando as classes, que pode ter **nome**, **multiplicidade** e **seta de navegabilidade**.

![Pessoa escreve Livro](imagens/07-associacao-pessoa-livro.png)

![Livro pertence Categoria](imagens/08-associacao-livro-categoria.png)

*Figuras 9 e 10 — Associações simples nomeadas.*

### 4.1 Associação na implementação

Na implementação, um objeto **A usa** um objeto **B** chamando um **método público** de B.

![Proprietario possui Carro](imagens/09-associacao-proprietario-carro.png)

*Figura 11 — Associação "Proprietário possui Carro".*

> **Observação sobre a Figura 11:** o método `digirir()` deveria ser `dirigir()`, e a associação está **sem multiplicidade** — por exemplo, `1` do lado de `Proprietario` e `0..*` do lado de `Carro`.

### 4.2 Associação unária (reflexiva)

Ocorre quando uma classe se relaciona **com ela mesma**, ou seja, instâncias de uma classe se relacionam com **outras instâncias da mesma classe**.

![Funcionario com associação reflexiva Chefia](imagens/10-associacao-reflexiva-chefia.png)

*Figura 12 — Associação reflexiva: um funcionário chefia outros funcionários.*

> **Observação sobre a Figura 12:**
> - A multiplicidade `0...*` (três pontos) está incorreta: o correto é **`0..*`** (dois pontos). Falta também a multiplicidade da outra ponta (`0..1` — cada funcionário tem no máximo um chefe).
> - O atributo `codChefe` é **redundante**: a informação já vem do relacionamento. Isso é uma "chave estrangeira" do banco de dados vazando para o modelo de classes (ver Passo 4, seção 7.2).

### 4.3 Da associação ao código (Java)

![Potencia --saída--> Grafico](imagens/11-associacao-potencia-grafico-rotulo.png)

![Potencia com atributo saida: Grafico](imagens/12-associacao-potencia-grafico-atributo.png)

*Figuras 13 e 14 — A mesma associação representada como linha rotulada (acima) e como atributo `saida : Grafico` (abaixo).*

As duas figuras dizem a mesma coisa: a associação navegável de `Potencia` para `Grafico` vira um **atributo do tipo `Grafico`** na classe `Potencia`. Em Java:

```java
public class Grafico {
    private boolean preenchido;
    private char caractere;

    public Grafico(boolean preenchido, char caractere) {
        this.preenchido = preenchido;
        this.caractere = caractere;
    }

    public void plotar() {
        // desenha o gráfico
    }
}

public class Potencia {
    private int inicial;
    private int quantidade;
    private Grafico saida;          // ← a associação "saída"

    public Potencia(int inicial, int quantidade) {
        this.inicial = inicial;
        this.quantidade = quantidade;
    }

    public void conecta(Grafico saida) {
        this.saida = saida;         // A passa a conhecer B
    }

    public void apresenta() {
        saida.plotar();             // A usa B chamando um método público de B
    }
}
```

> **Observação sobre as Figuras 13 e 14:** o método aparece como `apresenta() : void conecta` (texto residual). Além disso, os atributos estão **públicos** (`+`); o ideal é que sejam **privados** (`-`). Desenhar a linha **e** o atributo `saida` ao mesmo tempo é redundante — use **uma** das duas formas, preferencialmente a linha.

---

## 5. Agregação e composição

**Agregação** e **composição** são casos especiais de associação que representam relacionamentos **todo-parte** ("tem um"): uma classe é **formada por**, ou **contém**, objetos de outras classes.

Exemplos:
- Um carro **contém** portas;
- Um computador **é composto de** CPU, teclado, mouse, monitor...

### 5.1 Composição

Relacionamento todo-parte **forte**, em que as partes **não existem independentes do todo**:

- Se o todo é **destruído**, as partes também são;
- Uma parte pertence a **um único todo** por vez.

**Notação:** **losango preenchido** (◆) do lado do **todo**.

![Composição: losango preenchido do lado Todo](imagens/18-composicao-notacao.png)

*Figura 15 — Notação de composição.*

![Pedido ◆— ItemPedido](imagens/19-composicao-pedido-item.png)

![Livro ◆— Capitulo](imagens/20-composicao-livro-capitulo.png)

*Figuras 16 e 17 — Composição: o todo tem multiplicidade `1`; as partes, `1..*`.*

![Funcionario ◆— Dependente](imagens/21-composicao-funcionario-dependente.png)

*Figura 18 — Composição: um dependente só existe no sistema enquanto o funcionário existir.*

> **Correção em relação à versão anterior dos slides:** os slides afirmavam que "o lado todo deve **sempre** ter multiplicidade 1". Pela UML, a multiplicidade do todo na composição pode ser **`1` ou `0..1`** — o que não pode é ser maior que 1 (a parte não pode pertencer a dois todos ao mesmo tempo).

### 5.2 Agregação

Relacionamento todo-parte **mais fraco** que a composição — ou seja, que **não** satisfaz um ou mais dos critérios da composição:

- A destruição do todo **não** implica a destruição das partes;
- Uma parte **pode** pertencer a vários todos.

**Notação:** **losango vazado** (◇) do lado do **todo**.

![Agregação: losango vazado do lado Todo](imagens/15-agregacao-notacao.png)

*Figura 19 — Notação de agregação.*

![Time ◇— Atletas](imagens/16-agregacao-time-atletas.png)

![Estante ◇— Livro](imagens/17-agregacao-estante-livro.png)

*Figuras 20 e 21 — Agregação: o todo tem multiplicidade `1`; as partes, `1..*`. Se o time acabar, os atletas continuam existindo.*

> **Observação sobre a Figura 20:** o nome da classe deveria estar no **singular**: `Atleta`.

![Carro ◇— Motor](imagens/22-agregacao-carro-motor.png)

*Figura 22 — Agregação: o motor pode ser retirado de um carro e montado em outro.*

### 5.3 Agregação × composição — como não confundir

| | Agregação ◇ | Composição ◆ |
|---|---|---|
| Força | Fraca | Forte |
| A parte vive sem o todo? | **Sim** | **Não** |
| A parte pode estar em vários todos? | Sim | Não (um por vez) |
| Destruir o todo destrói as partes? | Não | Sim |
| Exemplos | Time–Atleta, Carro–Motor | Pedido–ItemPedido, Livro–Capítulo |
| Em Java (típico) | A parte é **recebida** de fora (`setMotor(m)`) | A parte é **criada** pelo todo (`new ItemPedido(...)`) |

> **Atualização:** a especificação UML 2.5.1 define a agregação compartilhada (◇) com semântica **imprecisa**, que "varia conforme o domínio". Por isso, muitos autores recomendam usar **associação simples** quando houver dúvida e reservar o losango para a **composição**, que tem significado bem definido.

---

## 6. Generalização (herança)

A **generalização** identifica **classes-mãe** (superclasses, mais gerais) e **classes-filhas** (subclasses, especializadas), mostrando a ocorrência de **herança** e, possivelmente, de **métodos polimórficos** nas subclasses.

- Representa relacionamentos entre **classes** do tipo **"é um"** — ex.: um cachorro *é um* mamífero;
- Permite organizar as classes **hierarquicamente**;
- É uma forma de **reutilização**: novas classes são criadas a partir das existentes, absorvendo seus atributos e comportamentos e acrescentando o que for necessário.

### 6.1 Abstração de generalização/especialização

- **Generalização (de baixo para cima):** a partir de duas ou mais classes, abstrai-se uma classe mais genérica;
- **Especialização (de cima para baixo):** de uma classe geral, deriva-se outra mais específica;
- Subclasses satisfazem **todas** as propriedades da superclasse;
- Deve haver **ao menos uma propriedade** que distingue duas subclasses — caso contrário, elas não precisam existir.

**Notação:** linha contínua com **ponta de triângulo vazado** (▷), partindo da **subclasse** e apontando para a **superclasse**.

> **Correção em relação à versão anterior dos slides:** os slides diziam apenas "uma seta do lado da classe mais geral". É preciso especificar o **triângulo vazado** — uma seta comum (→) significa *navegabilidade de associação*, outro conceito.

> **Complemento — classes abstratas:** uma superclasse que não deve ser instanciada (ex.: `Pessoa`, com subclasses `PessoaFisica` e `PessoaJuridica`) é uma **classe abstrata**, indicada com o nome em *itálico* ou com `{abstract}`.

---

## 7. Construindo o diagrama de classes

### 7.1 Qual relacionamento usar?

```
A subclasse "é do tipo" da superclasse (aproveita atributos/métodos)?
├── Sim → GENERALIZAÇÃO
└── Não → Existe relação todo-parte?
          ├── Sim → A parte vive sem o todo?
          │         ├── Sim → AGREGAÇÃO
          │         └── Não → COMPOSIÇÃO
          └── Não → ASSOCIAÇÃO
```

### 7.2 Passos para elaborar o diagrama

**Passo 1 — Liste as classes candidatas.**
Com base nos **casos de uso**, faça uma lista das possíveis classes. Se há um caso de uso de cadastro, certamente haverá uma classe para guardar os dados cadastrados. Relatórios **não** são classes: eles **usam** várias classes para obter os dados.

Exemplo (sistema de laboratório de exames):

| Classe | Origem provável |
|---|---|
| `Paciente` | Caso de uso "Cadastrar paciente" |
| `Exame` | "Cadastrar exame" |
| `PedidoExame` | "Registrar pedido de exame" |
| `ResultadoExame` | "Registrar resultado" |
| `Medico` | "Cadastrar médico" |
| `Convenio` | "Cadastrar convênio" |
| `Cidade`, `UF` | Endereço do paciente/médico |
| `GrupoExame` | "Cadastrar grupo de exames" |

> **Observação:** nos slides as classes aparecem no plural (*Médicos, Convênios, Cidades, UF's*). Nomes de classe ficam **no singular** — a classe descreve **um** objeto.

**Passo 2 — Defina os atributos.**
Para cada classe, relacione os possíveis atributos. A maioria já aparece no **documento de requisitos** — volte a ele sempre que tiver dúvidas.

**Passo 3 — Estabeleça os relacionamentos.**
Para cada classe, defina seu relacionamento com as demais: associação (unária ou binária), generalização/especialização, agregação ou composição.

**Passo 4 — Defina as multiplicidades.**
Estabeleça a multiplicidade de cada relacionamento e **elimine os atributos que podem ser obtidos pelo relacionamento** (ex.: `codChefe` na Figura 12, ou `codCidade` em `Paciente` se já existe a associação com `Cidade`).

---

## 8. Diagrama de sequência

O **diagrama de sequência** determina a **sequência de eventos** de um processo, identificando **quais mensagens** são trocadas entre os elementos envolvidos e **em que ordem**.

Ele se apoia nos dois diagramas anteriores:
- **Casos de uso:** cada caso de uso é um processo iniciado por um ator — normalmente, **um diagrama de sequência por caso de uso** (ou por fluxo relevante);
- **Classes:** as classes do diagrama de classes tornam-se **objetos** no diagrama de sequência, e as mensagens tornam-se **métodos**.

> **Dica:** o tempo corre **de cima para baixo**. Os participantes ficam alinhados no topo, da esquerda para a direita.

### 8.1 Elementos

| Elemento | Notação | Significado |
|---|---|---|
| **Ator** | Boneco (igual ao de casos de uso) com linha de vida abaixo | Usuário externo que dispara o processo |
| **Objeto / participante** | Retângulo `nome : Classe` | Instância que participa da interação |
| **Linha de vida** (*lifeline*) | Linha **tracejada** vertical | Tempo em que o participante existe no processo |
| **Destruição** | **X** no fim da linha de vida | O objeto é destruído |
| **Ativação** (foco de controle) | Retângulo **estreito** sobre a linha de vida | Período em que o objeto está executando um método |

![Ator Atendente com linha de vida](imagens/23-sequencia-ator.png)

*Figura 23 — Ator com linha de vida.*

![Linhas de vida de um ator e de um objeto](imagens/24-sequencia-linha-de-vida.png)

*Figura 24 — Linhas de vida de um ator e de um objeto.*

![Linha de vida do objeto Pedido interrompida por um X](imagens/25-sequencia-destruicao.png)

*Figura 25 — Destruição de objeto.*

![Lifeline0 : Class0 com barra de ativação](imagens/26-sequencia-ativacao.png)

*Figura 26 — Foco de controle (ativação).*

### 8.2 Mensagens

As **mensagens** representam a ocorrência de **eventos** e normalmente correspondem à **chamada de um método** do objeto que a recebe. Elas são **numeradas** na ordem em que ocorrem (`1`, `1.1`, `2`...); a numeração aninhada (`1.1`, `1.1.1`) indica mensagens disparadas **durante** a execução de outra.

Mensagens podem ser trocadas entre quaisquer participantes:

![Mensagens entre atores e entre ator e objeto](imagens/27-sequencia-mensagens-ator.png)

![Mensagens entre objetos e entre objeto e ator](imagens/28-sequencia-mensagens-objeto.png)

*Figuras 27 e 28 — Mensagens: ator–ator, ator–objeto, objeto–objeto e objeto–ator.*

> **Observação sobre a Figura 28:** a legenda interna da primeira linha diz "Mensagens simples entre **ator e objeto**", mas o exemplo é entre **dois objetos** (`Nota_Fiscal` → `Estoque`).

> **Atenção:** mensagens entre **dois atores** (primeira linha da Figura 27) acontecem **fora** do sistema e, por isso, raramente são modeladas — o diagrama de sequência descreve o que o **sistema** faz.

#### Tipos de mensagem

| Tipo | Notação | Significado |
|---|---|---|
| **Síncrona** | Linha contínua, **seta cheia** (▶) | O chamador **espera** a resposta antes de continuar |
| **Assíncrona** | Linha contínua, **seta aberta** (→) | O chamador **não espera**; a execução segue em paralelo |
| **Retorno** | Linha **tracejada**, seta aberta | Devolve o resultado (valor ou sucesso/falha) ao chamador |
| **Autochamada** | Seta que sai e volta à mesma linha de vida | O objeto chama um método **de si mesmo** |

![Mensagem do objeto Nota_Fiscal para o ator Cliente](imagens/29-sequencia-mensagem-objeto-ator.png)

*Figura 29 — Mensagem de um objeto para um ator.*

![Funcionario envia mensagem síncrona Consultar Cliente para Interface Banco](imagens/30-sequencia-mensagem-sincrona.png)

*Figura 30 — Mensagem síncrona.*

![Analista de TI envia mensagens assíncronas para Interface Sistema](imagens/31-sequencia-mensagem-assincrona.png)

*Figura 31 — Mensagens assíncronas: o backup e a atualização do antivírus rodam em paralelo.*

![Pessoa_Fisica envia valCpf para si mesma](imagens/32-sequencia-autochamada.png)

*Figura 32 — Autochamada (autodelegação).*

> **Complemento — fragmentos combinados:** para representar condições e repetições, a UML usa **quadros** sobre as mensagens: `alt` (se/senão), `opt` (opcional, só "se"), `loop` (repetição) e `par` (paralelo). Exemplo: um `alt` com `[senha válida]` / `[senha inválida]`.

### 8.3 Estereótipos de análise: *boundary*, *control* e *entity*

| Estereótipo | Ícone | Papel |
|---|---|---|
| `<<boundary>>` (fronteira) | Círculo com uma barra "T" à esquerda | Faz a comunicação entre os **atores** e o sistema — telas, interfaces, APIs |
| `<<control>>` (controle) | Círculo com uma seta | Intermediário entre *boundary* e as demais classes: **interpreta** os eventos da interface e repassa as ações |
| `<<entity>>` (entidade) | Círculo sublinhado | Guarda os **dados** do domínio (`Conta`, `Cliente`) |

![Estereótipo boundary: Interface Sistema](imagens/33-sequencia-boundary.png)

*Figura 33 — Estereótipo `<<boundary>>`.*

![Cliente, Interface Banco e Controlador Banco](imagens/34-sequencia-boundary-control.png)

*Figura 34 — Uso dos estereótipos `<<boundary>>` e `<<control>>`.*

> **Observação sobre a Figura 34:** os ícones estão **trocados** em relação aos nomes. *Interface Banco* deveria ter o ícone de **boundary** (círculo com "T") e *Controlador Banco* o ícone de **control** (círculo com seta). O fluxo correto é **Ator → Boundary → Control → Entity**.

> **Complemento:** o estereótipo `<<entity>>` não aparecia nos slides, mas completa o padrão **BCE** (*Boundary–Control–Entity*), de Jacobson. Ele é a origem do padrão **MVC**: *boundary* ≈ *View*, *control* ≈ *Controller*, *entity* ≈ *Model*.

### 8.4 Exemplo completo — Emitir saldo

![Diagrama de sequência sd Emitir Saldo](imagens/35-sequencia-emitir-saldo.png)

*Figura 35 — Diagrama de sequência do processo de emissão de saldo.*

Leitura do diagrama:
1. O **Cliente** insere o cartão; o número da conta é usado para **consultar a conta**;
2. O sistema **solicita a senha**; o cliente a informa e ela é **validada** em `Conta_Comum`;
3. O sistema consulta o **saldo** da conta e o devolve ao cliente.

> **Observação sobre a Figura 35:**
> - Assim como na Figura 34, os ícones de *Controlador Banco* e *Interface Banco* estão **trocados**: o ator deveria falar primeiro com a **interface** (boundary).
> - O retorno `verdadeiro: int` deveria ser do tipo **`boolean`**, e o retorno `Vendedor: Int` não tem relação com o processo — seria algo como `conta: ContaComum`.
> - O caminho "senha inválida" não aparece; ele seria modelado com um fragmento `alt`.

---

## 9. Diagrama de máquina de estados

A **modelagem dirigida a eventos** mostra como o sistema **reage a eventos** externos e internos. Ela parte da suposição de que um sistema tem um **número finito de estados** e que **eventos** (estímulos) causam **transições** de um estado para outro.

- A UML apoia essa modelagem com o **diagrama de máquina de estados**, baseado nos *Statecharts* de Harel (1987);
- O diagrama mostra **estados** e **eventos** que causam transições;
- Ele **não** mostra o fluxo de dados, mas pode indicar o **processamento** realizado em cada estado.

> **Observação de nomenclatura:** "diagrama de estados" e "diagrama de máquina de estados" são o **mesmo** diagrama — o nome oficial na UML 2 é **máquina de estados**.

### 9.1 Notação

| Elemento | Notação |
|---|---|
| **Estado** | Retângulo de **cantos arredondados** |
| **Ação no estado** | Texto após **"Faça:"** (*do*) dentro do estado; também **"Entrada:"** (*entry*) e **"Saída:"** (*exit*) |
| **Transição** | **Seta rotulada** com o evento (estímulo) que a dispara |
| **Estado inicial** | Círculo **preenchido** (●) |
| **Estado final** | Círculo preenchido dentro de outro círculo (◉) |

> **Complemento — sintaxe completa da transição:** `evento [condição] / ação`. Ex.: `Iniciar [porta fechada] / ligarMagnetron()`. A condição entre colchetes é chamada de *guarda*.

### 9.2 Exemplo — forno de micro-ondas

O forno tem um interruptor de **potência** (total ou meia), um **teclado numérico** para o tempo, um botão **iniciar/cancelar** e um **display** alfanumérico. A sequência de uso é:

1. Selecionar o nível de potência (meia ou total);
2. Informar o tempo de cozimento pelo teclado numérico;
3. Pressionar **Iniciar** — o alimento é cozido pelo tempo selecionado.

Requisitos adicionais: por segurança, o forno **não opera com a porta aberta**; ao fim do cozimento, uma **campainha** é acionada; o display mostra alertas e mensagens de advertência.

![Diagrama de máquina de estados do forno de micro-ondas](imagens/36-estados-micro-ondas.png)

*Figura 36 — Diagrama de máquina de estados de um forno de micro-ondas (SOMMERVILLE, 2018).*

### 9.3 Detalhando estados e estímulos

Em uma especificação detalhada, o diagrama vem acompanhado de **tabelas** que descrevem cada estado e cada estímulo:

![Tabela de estados do micro-ondas](imagens/37-estados-micro-ondas-tabela-estados.png)

*Figura 37 — Estados do forno de micro-ondas.*

![Tabela de estímulos do micro-ondas](imagens/38-estados-micro-ondas-tabela-estimulos.png)

*Figura 38 — Estímulos do forno de micro-ondas.*

### 9.4 Explosão de estados e superestados

O número de estados **cresce rapidamente**. Em sistemas grandes, é preciso **esconder detalhes** usando um **superestado** (estado composto): em um modelo de alto nível ele aparece como **um único estado** e, em um diagrama separado, é **expandido** para mostrar os estados internos.

> **Exemplo:** no micro-ondas, o estado *Operação* poderia ser um superestado contendo *Verificar status*, *Cozinhar*, *Alarme* e *Concluído*.

---

## 10. Diagrama de atividades

**Modelos dirigidos a dados** mostram a sequência de ações envolvidas no processamento de uma **entrada** até a geração da **saída** correspondente. São especialmente úteis na **análise de requisitos**, por mostrarem o processamento **do início ao fim**.

O diagrama de atividades pode modelar:
- um **método** ou **algoritmo**;
- um **processo de negócio** completo (*workflow*);
- a **modelagem organizacional** para engenharia de processos.

> **Correção em relação à versão anterior dos slides:** os slides diziam que a UML 2.0 "introduziu" os diagramas de atividades. Na verdade, eles **já existiam na UML 1.x** (como um caso especial de máquina de estados). A UML 2.0 **reformulou** sua semântica, baseando-a em **fluxo de tokens** (inspirado em redes de Petri), o que os tornou mais próximos dos diagramas de fluxo de dados.

### 10.1 Notação

| Elemento | Notação | Significado |
|---|---|---|
| **Nó inicial** | ● | Início do fluxo |
| **Ação** | Retângulo arredondado | Um passo do processo |
| **Fluxo** | Seta | Ordem das ações |
| **Decisão / fusão** | Losango ◇ | Escolha de caminho com **guardas** `[condição]` / reunião de caminhos |
| **Bifurcação** (*fork*) | Barra grossa com **uma entrada e várias saídas** | Ações executadas **em paralelo** |
| **Junção** (*join*) | Barra grossa com **várias entradas e uma saída** | Espera **todas** as ações paralelas terminarem |
| **Nó final** | ◉ | Fim do fluxo |

![Diagrama de atividades: como fazer um bolo](imagens/39-atividades-bolo.png)

*Figura 39 — Diagrama de atividades de como fazer um bolo.*

Leitura do diagrama:
1. Depois de **procurar a receita**, uma **bifurcação** dispara três ações em paralelo: misturar os secos, misturar os molhados e aquecer o forno;
2. Uma **junção** espera as duas misturas para **misturar tudo**;
3. Outra **junção** espera a massa pronta **e** o forno quente para **assar**;
4. Uma **decisão** verifica: `[não pronto]` → volta a assar; `[pronto]` → **tirar do forno**.

> **Complemento — raias (*swimlanes*):** o diagrama pode ser dividido em **partições** verticais, uma por responsável (ex.: *Cliente*, *Sistema*, *Financeiro*), deixando claro **quem** executa cada ação. É muito usado para modelar processos de negócio.

> **Atividades × fluxograma:** o diagrama de atividades parece um fluxograma, mas vai além: representa **paralelismo** (*fork/join*), **responsáveis** (raias) e **fluxo de objetos**.

---

## 11. Boas práticas e erros comuns

**Boas práticas**

- Comece pelo **domínio**: as classes vêm dos **substantivos** dos requisitos e dos casos de uso;
- Use nomes de classe **no singular** e nomes de associação como **verbos**;
- Sempre informe a **multiplicidade** dos dois lados de uma associação;
- Mantenha os atributos **privados** e exponha comportamento por métodos públicos;
- Faça **um diagrama de sequência por caso de uso** (ou por fluxo importante), usando objetos das classes já modeladas;
- Use máquina de estados apenas para objetos com **comportamento rico dependente de estado** (pedido, matrícula, dispositivo) — não para todas as classes.

**Erros comuns**

- Colocar **chaves estrangeiras** como atributos (`codChefe`, `idCidade`) quando já existe o relacionamento;
- Usar **herança** quando a relação é "tem um" (ex.: `Carro extends Motor`) — prefira **composição/agregação**;
- Confundir os símbolos: **◆ composição**, **◇ agregação**, **▷ generalização**, **→ navegabilidade**;
- Colocar o losango do lado da **parte** — ele fica sempre do lado do **todo**;
- Escrever multiplicidade com três pontos (`0...*`) em vez de dois (`0..*`);
- Criar uma classe para cada **relatório** ou **tela** no modelo de domínio;
- No diagrama de sequência, enviar mensagens que **não existem como método** na classe de destino;
- Confundir **estados** (situações: *Aguardando*, *Habilitado*) com **ações** (*Calcular*, *Enviar*) no diagrama de máquina de estados.

> **Do diagrama ao código:** em equipes atuais, os diagramas costumam ser feitos com ferramentas **texto-para-diagrama**, como **PlantUML** e **Mermaid**, que podem ser versionadas no Git junto com o código e renderizadas no GitHub/GitLab. Exemplo em Mermaid:
>
> ```mermaid
> classDiagram
>     Pedido "1" *-- "1..*" ItemPedido : contém
>     Time "1" o-- "1..*" Atleta : possui
>     Pessoa <|-- PessoaFisica
> ```

---

## Referências

- ERICKSON, J.; SIAU, K. Can UML be simplified? Practitioner use of UML in separate domains. In: **EMMSAD**, 2007. p. 87-96.
- HAREL, D. Statecharts: a visual formalism for complex systems. **Science of Computer Programming**, v. 8, n. 3, p. 231-274, 1987.
- MELO, A. C. **Desenvolvendo aplicações com UML 2.0**: do conceitual à implementação. 2. ed. Rio de Janeiro: Brasport, 2004.
- OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML), Version 2.5.1**. 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1.
- PRESSMAN, R. S.; MAXIM, B. R. **Engenharia de software**: uma abordagem profissional. 9. ed. Porto Alegre: AMGH, 2021.
- SOMMERVILLE, I. **Engenharia de software**. 10. ed. São Paulo: Pearson, 2018.
- STAIR, R. M.; REYNOLDS, G. W. **Princípios de sistemas de informação**. 11. ed. São Paulo: Cengage Learning, 2015.
- WAZLAWICK, R. S. **Análise e projeto de sistemas de informação orientados a objetos**. 2. ed. Rio de Janeiro: Elsevier, 2011. (Série SBC).
