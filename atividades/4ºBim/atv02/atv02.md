# ATIVIDADE 03 — ESPECIFICAÇÃO DE REQUISITOS DE SOFTWARE (SRS)
## Sistema de Agendamento de Consultório Médico — Etapa 3: Diagrama de Classes

**Disciplina:** Engenharia de Software — TADS · IFPR Campus Cascavel
**Professor:** Nelson Bellincanta Filho

---

## INTRODUÇÃO

Na **Etapa 1** você especificou os requisitos (RF e RNF) do Sistema de Agendamento de Consultório Médico e, na **Etapa 2**, descreveu os **casos de uso**, ou seja, o que o sistema faz do ponto de vista dos atores. Agora vamos modelar a **estrutura** do sistema: quais informações ele precisa guardar, como essas informações se organizam em classes e como as classes se relacionam.

O **diagrama de classes** é o diagrama mais utilizado da UML. Ele mostra as classes identificadas para o sistema, com seus **atributos** (estado) e **métodos** (comportamento), e os **relacionamentos** entre elas. É a ponte entre os requisitos e o código: a partir dele saem as classes da implementação e, mais adiante, o modelo do banco de dados. Por isso, cada classe precisa ter **origem nos requisitos e nos casos de uso** já escritos no SRS.

Nesta **Etapa 3** você deve criar uma nova seção no SRS:

| Seção | Conteúdo |
|:-----:|:---------|
| 5.1 | Identificação das Classes — lista das classes e sua origem nos casos de uso e requisitos |
| 5.2 | Diagrama de Classes — diagrama UML completo, com atributos, métodos e relacionamentos |
| 5.3 | Descrição dos Relacionamentos — justificativa do tipo e da multiplicidade de cada relacionamento |

As seções de Backlog do Produto, Matriz de Rastreabilidade, Glossário e Anexos ficam para as próximas etapas.

---

## MATERIAL DE APOIO

- **Estudo de caso:** `atv01.md` (Sistema de Agendamento de Consultório Médico)
- **Seu SRS das Etapas 1 e 2:** continue no **mesmo projeto do Overleaf**; os casos de uso (4.1) e os requisitos (3.1 e 3.2) são o ponto de partida para encontrar as classes
- **Aula 05 — Diagrama de Classes**: notação, visibilidade, relacionamentos, multiplicidade e os 4 passos para elaborar o diagrama
- **Eclipse Papyrus:** ferramenta obrigatória para o diagrama ([eclipse.org/papyrus](https://eclipse.dev/papyrus/)). Use o **mesmo projeto Papyrus da Etapa 2**

---

## O QUE DEVE SER FEITO

### Antes de começar — revisão das Etapas 1 e 2

- Aplique no SRS as **correções apontadas nas devolutivas** das etapas anteriores
- Releia os **casos de uso da seção 4.1**: os substantivos que aparecem nos fluxos (paciente, consulta, profissional, consultório, horário, lembrete...) são candidatos a classes
- Releia os **RF da seção 3.1**: os campos citados em **Entradas** e **Saídas** são candidatos a atributos
- No arquivo `.tex`, crie a nova seção **logo após a seção 4** (Casos de Uso):

```latex
\section{Modelo de Classes}

\subsection{Identificação das Classes}
...

\subsection{Diagrama de Classes}
...

\subsection{Descrição dos Relacionamentos}
...
```

---

### SUBSEÇÃO 5.1: Identificação das Classes

Corresponde aos **Passos 1 e 2** vistos em aula.

- Identifique **no mínimo 8 classes** do domínio do sistema da clínica
- Para cada classe, apresente em uma **tabela**:
  - **Classe** (nome no singular, iniciando com letra maiúscula: `Paciente`, `Consulta`)
  - **Responsabilidade** (uma frase: o que a classe representa ou guarda)
  - **Origem** (UCs e RFs em que a classe aparece, usando os mesmos IDs do SRS: `UC-001, RF02`)

```latex
\begin{table}[H]
\centering
\caption{Classes identificadas}
\begin{tabular}{|l|p{6cm}|l|}
\hline
\textbf{Classe} & \textbf{Responsabilidade} & \textbf{Origem} \\ \hline
Paciente & ... & UC-001, RF01 \\ \hline
... & ... & ... \\ \hline
\end{tabular}
\end{table}
```

- Lembre-se: **relatórios não são classes**. O caso de uso *Gerar Relatório de Ocupação* usa dados de várias classes (consultas, consultórios, profissionais); ele não vira uma classe `RelatorioOcupacao`
- **Telas e o próprio sistema não são classes de domínio** (`TelaAgendamento`, `Sistema`). Modele as **informações** do negócio
- Toda classe deve ter **origem** em pelo menos um UC ou RF. Se uma classe não tem origem, ou falta um requisito no SRS, ou a classe não é necessária

---

### SUBSEÇÃO 5.2: Diagrama de Classes

Corresponde aos **Passos 2, 3 e 4** vistos em aula.

#### Classes, atributos e métodos

- O diagrama deve conter **todas as classes** listadas na 5.1, com os **mesmos nomes**
- Cada classe deve ter os **três compartimentos**: nome, atributos e métodos
- **Atributos:** visibilidade, nome e tipo (ex.: `- dataHora : Date`)
- **Métodos:** visibilidade, nome, parâmetros com tipo e tipo de retorno (ex.: `+ cancelar(motivo : String) : boolean`)
- Use a **visibilidade** corretamente:
  - `-` **privada** para os atributos (encapsulamento)
  - `+` **pública** para os métodos que outras classes usam
  - `#` **protegida** quando um atributo ou método deve ser acessível às subclasses
- Cada classe deve ter **pelo menos 3 atributos** e **pelo menos 1 método** além de *getters* e *setters* (que **não** precisam ser desenhados)
- Os métodos representam **comportamentos do negócio** coerentes com os casos de uso (ex.: confirmar, cancelar, verificar disponibilidade), e não passos de interface ("clicarSalvar")
- Para atributos com valores fixos (ex.: status da consulta), é permitido usar uma **enumeração** (`«enumeration» StatusConsulta`)

#### Relacionamentos

O diagrama deve conter **obrigatoriamente pelo menos um** de cada tipo de relacionamento visto em aula:

| Tipo | Significado | Notação |
|:-----|:------------|:--------|
| **Associação binária** | "usa": classes independentes que colaboram | Linha simples, com **nome** (verbo) e, se fizer sentido, **seta de navegabilidade** |
| **Associação unária (reflexiva)** | instância de uma classe ligada a instâncias da **mesma** classe | Linha que sai e volta para a mesma classe |
| **Agregação** | "é parte de": a parte **sobrevive** sem o todo | Losango **vazio** do lado do **todo** |
| **Composição** | "é parte essencial de": a parte **não existe** sem o todo | Losango **preenchido** do lado do **todo**, com multiplicidade **1** nesse lado |
| **Generalização** | "é um": a subclasse herda da superclasse | Seta com ponta **triangular vazia** apontando para a **superclasse** |

- Use o roteiro da aula para decidir o tipo de cada relacionamento:
  1. A subclasse "é do tipo" da superclasse e aproveita seus atributos/métodos? → **Generalização**
  2. Não? Existe relação **todo-parte**? → A parte vive sem o todo? **Sim:** agregação. **Não:** composição
  3. Não há todo-parte? → **Associação**
- Na generalização, deve haver **pelo menos um atributo ou método** que diferencie cada subclasse. Atributos comuns ficam **somente na superclasse**
- Todas as associações, agregações e composições devem ter **multiplicidade nas duas pontas** (`1`, `0..1`, `*`, `1..*`, `2..7`...)
- Nomeie as associações com um **verbo ou frase verbal** (ex.: *realiza*, *atende*, *ocorre em*)
- **Elimine atributos que podem ser obtidos pelo relacionamento** (Passo 4): se `Consulta` está associada a `Paciente`, ela **não** precisa de um atributo `nomePaciente` nem `idPaciente`

#### Regras de negócio que o modelo deve suportar

O modelo deve permitir representar as regras do estudo de caso e dos seus requisitos, por exemplo:

- os **5 consultórios** da clínica e a consulta que ocorre em cada um
- a **agenda** e os **horários de atendimento** de cada profissional
- o **status** da consulta (agendada, confirmada, cancelada, realizada, falta...) e o **cancelamento/remarcação**
- os **lembretes** enviados ao paciente para reduzir faltas
- os **usuários** do sistema e seus **perfis de acesso** (LGPD)

#### Ferramenta e exportação

- O diagrama deve ser feito **obrigatoriamente no Eclipse Papyrus**, no **mesmo projeto** da Etapa 2 (*botão direito no modelo → New Diagram → Class Diagram*)
- Exporte o diagrama como imagem (*botão direito no diagrama → File → Export → Export All Diagrams*, ou *Export As Image*) em **PNG** ou **SVG/PDF**, com resolução suficiente para que atributos e multiplicidades fiquem **legíveis** no documento
- Se o diagrama ficar grande, use a página em **paisagem** (`\begin{landscape}` do pacote `pdflscape`) ou divida-o em **duas figuras** por área (ex.: agendamento e controle de acesso), mantendo as classes compartilhadas com os mesmos nomes
- Insira a figura com legenda:
  - `\caption{Diagrama de Classes --- Sistema de Agendamento de Consultório Médico}`

---

### SUBSEÇÃO 5.3: Descrição dos Relacionamentos

- Para **cada relacionamento** do diagrama, descreva em uma tabela ou lista:
  - **Classes envolvidas** e **tipo** do relacionamento
  - **Multiplicidade** e a leitura dela em português (ex.: *"um paciente pode ter zero ou mais consultas; cada consulta pertence a exatamente um paciente"*)
  - **Justificativa** do tipo escolhido, com base no roteiro da aula (por que é composição e não agregação? por que é herança e não associação?)
- A justificativa deve ser coerente com os **requisitos e casos de uso**: se um RF diz que a consulta cancelada continua no histórico, isso influencia a decisão entre agregação e composição

---

## ERROS COMUNS — EVITE!

| Erro | Exemplo | Como corrigir |
|:-----|:--------|:--------------|
| Relatório modelado como classe | Classe `RelatorioOcupacao` | O relatório é **gerado a partir** de várias classes; ele não é uma classe de domínio |
| Tela, controle ou o próprio sistema como classe | `TelaAgendamento`, `Sistema` | Modele as **informações do negócio**, não a interface |
| Nome de classe no plural ou genérico | `Pacientes`, `Dados`, `Cadastro` | Nome no **singular** e específico: `Paciente` |
| Atributo sem tipo ou sem visibilidade | `nome` | `- nome : String` |
| Atributo duplicando um relacionamento | `Consulta` com `nomePaciente` e associada a `Paciente` | Remova o atributo: a informação vem **pelo relacionamento** |
| Método que é um passo de tela | `+ clicarConfirmar()` | Método é **comportamento do negócio**: `+ confirmar() : void` |
| Herança sem "é um" | `Consulta` herda de `Paciente` | Use generalização só quando a subclasse **é do tipo** da superclasse |
| Atributo repetido na superclasse e nas subclasses | `nome` em `Usuario` e em `Medico` | Atributos comuns ficam **somente na superclasse** |
| Seta da generalização invertida | Seta apontando para a subclasse | O triângulo vazio fica do lado da **superclasse** |
| Losango do lado errado | Losango junto da parte | O losango fica do lado do **todo** |
| Composição em que a parte sobrevive ao todo | Consultório compõe Profissional | Se a parte existe sem o todo, é **agregação** (ou associação) |
| Composição com multiplicidade diferente de 1 no todo | `0..*` do lado do todo | Na composição, o lado do **todo** é sempre **1** |
| Multiplicidade faltando | Só um lado da associação tem multiplicidade | Defina a multiplicidade **nas duas pontas** |
| Associação sem nome | Linha simples entre `Medico` e `Consulta` | Dê um **verbo** à associação: *realiza*, *atende* |
| Classe sem origem nos requisitos | Classe `Estoque` sem UC ou RF | Toda classe deve ter **origem** em um UC ou RF da seção 3/4 |
| Nomes diferentes entre tabela e diagrama | `Profissional` na 5.1 × `Medico` no diagrama | Use exatamente o **mesmo nome** |
| Ator externo virando classe sem necessidade | Classe `ProvedorSMS` com atributos do serviço | O provedor é **ator**; modele o que o sistema guarda (ex.: o lembrete enviado) |
| Exemplos da imobiliária esquecidos no documento | Classe `Imovel` | Remova todos os exemplos do template |

---

## INSTRUÇÕES IMPORTANTES

- ✓ O trabalho deve ser entregue **individualmente**
- ✓ **Formato da entrega:**
  - o **SRS em .pdf** gerado no Overleaf, **contendo os diagramas** de caso de uso e de classes
  - o **projeto Papyrus em .zip**, com os arquivos `.di`, `.notation` e `.uml` contendo **os dois diagramas** (*File → Export → General → Archive File*, ou compacte a pasta do projeto no workspace do Eclipse)
- ✓ Os diagramas devem ser feitos **obrigatoriamente no Eclipse Papyrus**. Diagramas feitos em outras ferramentas não serão aceitos
- ✓ Entregue o **SRS completo** (seções 1 a 5), já com as correções das etapas anteriores
- ✓ Utilize **obrigatoriamente o [template](SRS.zip)** fornecido, no mesmo projeto das etapas anteriores
- ✓ **Não é permitido** copiar trabalhos de colegas
- ✓ **Utilize a terminologia apropriada** da engenharia de software e da UML
- ✓ Este documento será **continuado nas próximas etapas**: guarde o projeto do Overleaf e o projeto Papyrus

---

## REFERÊNCIAS

- **Sommerville, I.** (2018). *Engenharia de Software*. 10ª edição. Pearson.
- **Pressman, R. S.** (2010). *Engenharia de Software: uma abordagem profissional*. McGraw-Hill.
- **IEEE Std 830-1998.** *IEEE Recommended Practice for Software Requirements Specifications*.
- **Guedes, G. T. A.** (2018). *UML 2: uma abordagem prática*. 3ª edição. Novatec.
- **Melo, A. C.** (2004). *Desenvolvendo aplicações com UML 2.0: do conceitual à implementação*. 2ª edição. Brasport.
- **Booch, G.; Rumbaugh, J.; Jacobson, I.** (2012). *UML: guia do usuário*. 2ª edição. Elsevier.

---
