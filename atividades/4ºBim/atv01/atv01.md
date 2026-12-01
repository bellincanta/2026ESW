# ATIVIDADE 03 — ESPECIFICAÇÃO DE REQUISITOS DE SOFTWARE (SRS)
## Sistema de Agendamento de Consultório Médico — Revisão das Etapas 1 e 2

**Disciplina:** Engenharia de Software — TADS · IFPR Campus Cascavel
**Professor:** Nelson Bellincanta Filho

---

## INTRODUÇÃO

Nas **Atividades 01 e 02** você construiu as seções 1 a 4 do SRS do Sistema de Agendamento de Consultório Médico: Introdução, Descrição Geral, Requisitos Específicos (RF e RNF) e Casos de Uso com o diagrama UML. Cada trabalho foi devolvido com um **conceito** e um **comentário** apontando o que precisa ser corrigido.

Na prática profissional, um SRS nunca fica pronto na primeira versão: ele é **revisado** a cada rodada de validação com o cliente e com a equipe. Esta atividade simula esse ciclo. Você vai usar a devolutiva como uma **lista de não conformidades**, corrigir o documento e entregar uma **nova versão do SRS**, registrando o que foi alterado.

O objetivo é chegar a um SRS **consistente de ponta a ponta**: os atores da seção 2.3 são os mesmos dos casos de uso e do diagrama, todo requisito é mensurável, todo RF aparece em algum caso de uso e não sobra nada do exemplo da imobiliária.

| Seção | O que entregar nesta atividade |
|:-----:|:-------------------------------|
| 1 | Introdução completa (1.1 a 1.5) |
| 2 | Descrição Geral completa (2.1 a 2.5) |
| 3 | Requisitos Funcionais e Não Funcionais revisados |
| 4 | Casos de Uso (4.1) e Diagrama de Caso de Uso (4.2) revisados |
| Anexo | **Quadro de Correções** (novo — veja abaixo) |

As seções de **Backlog do Produto**, **Matriz de Rastreabilidade** e **Glossário** **não fazem parte deste trabalho** e não serão cobradas. **Remova-as do documento** (inclusive do sumário), mantendo apenas a seção de **Anexos**, onde ficará o Quadro de Correções.

---

## MATERIAL DE APOIO

- **Devolutiva das Atividades 01 e 02:** conceito e comentário recebidos em cada atividade, que são o **ponto de partida** desta entrega
- **Enunciados:** `atv01.md` (Etapa 1) e `atv02.md` (Etapa 2). Os requisitos mínimos de cada seção continuam valendo
- **Seu projeto no Overleaf:** continue no **mesmo projeto** das etapas anteriores
- **Seu projeto no Eclipse Papyrus:** continue no mesmo projeto da Etapa 2
- **Template LaTeX do SRS:** [📥 Baixar o template SRS.zip](SRS.zip) (para recuperar a estrutura original, se necessário)

---

## O QUE DEVE SER FEITO

### Passo 1 — Leia a devolutiva e liste as não conformidades

- Releia o comentário que você recebeu na **Atividade 01** e na **Atividade 02**
- Transforme cada ponto apontado em um item da lista de correções (ex.: *"faltam as subseções 1.1 a 1.5"*, *"diagrama sem «extend»"*)
- Se você **não entregou** alguma das atividades ou alguma seção, a seção faltante passa a ser uma correção obrigatória: ela deve ser feita **inteira** nesta entrega

---

### Passo 2 — Corrija o SRS

Além do que foi apontado na sua devolutiva, revise o documento inteiro com o **checklist** abaixo. Ele reúne os problemas que mais apareceram na correção da turma.

#### Capa e limpeza do template

- [ ] Título **Sistema de Agendamento de Consultório Médico** e seu nome na capa (sem colchetes, sem "Sistema ImoBill")
- [ ] Versão atualizada na capa: **Versão 3.0** com a data desta entrega
- [ ] **Nenhum** resto da imobiliária em todo o documento: RF, UC, figura `UC01.png`
- [ ] Seções de **Backlog do Produto**, **Matriz de Rastreabilidade** e **Glossário** removidas do documento e do sumário
- [ ] Textos de *Orientação* removidos das seções preenchidas
- [ ] Nenhum texto colado de ferramentas externas com marcas como `[cite: 1]`, `[A preencher]` ou figuras vazias

#### Seção 1 — Introdução

- [ ] Todas as subseções presentes e preenchidas: **1.1 Finalidade · 1.2 Escopo · 1.3 Definições, Acrônimos e Abreviações · 1.4 Referências · 1.5 Visão Geral do Documento**
- [ ] O escopo diz o que **não** faz parte do sistema (ex.: prontuário eletrônico completo, faturamento de convênios)
- [ ] Referências no padrão **ABNT NBR 6023**
- [ ] A Visão Geral (1.5) descreve a organização **atual** do documento

#### Seção 2 — Descrição Geral

- [ ] Todas as subseções presentes e preenchidas: **2.1 a 2.5**, incluindo **2.4 Restrições** e **2.5 Suposições e Dependências**
- [ ] A seção 2.3 lista **todos** os atores, inclusive o **sistema externo** de envio de mensagens (e-mail, SMS ou WhatsApp)
- [ ] Os **nomes dos atores** são os mesmos na 2.3, nas descrições dos casos de uso e no diagrama (não use "Funcionário" num lugar e "Recepcionista" em outro)
- [ ] **"Sistema" não é ator** em nenhum lugar do documento

#### Seção 3 — Requisitos Específicos

- [ ] **No mínimo 8 RF**, todos com a estrutura completa do RF01 do template (ID · Função · Descrição · Entradas · Fonte · Saídas · Destino · Ação · Requisitos · Pré-condições · Pós-condições · Efeitos colaterais · Requisitos Relacionados)
- [ ] Os RF resolvem **todos** os problemas do estudo de caso, inclusive **controle de acesso** (que deve ser RF, e não apenas RNF)
- [ ] **No mínimo 6 RNF**, de **pelo menos 4 categorias**, com a estrutura do RNF01 (ID · Categoria · Descrição · Condições de medição · Métrica de verificação · Requisitos Relacionados)
- [ ] Todo RNF tem **número ou critério testável** (nada de "rápido", "fácil", "seguro" sem métrica) e os valores são **realistas** para cerca de 200 agendamentos por semana
- [ ] Nenhum campo vazio: se não houver efeito colateral ou requisito relacionado, escreva **"Nenhum"**
- [ ] O campo **Requisitos Relacionados** de cada RF e RNF aponta para os casos de uso correspondentes (ex.: `RF02 · UC-001`)

#### Seção 4.1 — Descrição dos Casos de Uso

- [ ] **No mínimo 5 casos de uso** descritos, envolvendo **pelo menos 3 atores**
- [ ] Os obrigatórios estão presentes **com esses nomes**: **Agendar Consulta**, **Cancelar Consulta** (ou **Remarcar Consulta**) e **Gerar Relatório de Ocupação**
- [ ] Cada caso de uso tem nome **único** e é um **objetivo do ator** (nada de "CRUD", "Exibir erro" ou "Clicar em Salvar")
- [ ] Estrutura completa: ID · Descrição · Atores · Pré-condições · Pós-condições (sucesso) · Requisitos Relacionados · Fluxo Principal · Fluxos Alternativos · Fluxos de Exceção
- [ ] **Fluxo Principal** sem "se... senão", alternando ator e sistema, terminando com *"o caso de uso encerra com sucesso"*
- [ ] **No mínimo 2 fluxos alternativos** por caso de uso, cada um com **passo de origem** e **como termina**
- [ ] **No mínimo 3 fluxos de exceção** por caso de uso, com condição de erro, resposta do sistema e **mensagem exibida**
- [ ] **Pós-condição** é o estado do sistema, e não a mensagem de sucesso
- [ ] Autenticação aparece como **pré-condição**, e não como passo ou «include»
- [ ] Todo requisito citado **existe** na seção 3, e todo RF aparece em pelo menos um caso de uso ou no diagrama

#### Seção 4.2 — Diagrama de Caso de Uso

- [ ] Feito **obrigatoriamente no Eclipse Papyrus**, e a figura do PDF é a **imagem exportada do Papyrus** (não um redesenho em outra ferramenta)
- [ ] **Um único diagrama** com a visão geral do sistema (não um diagrama por caso de uso)
- [ ] **Fronteira do sistema** com o nome exato **Sistema de Agendamento de Consultório Médico**
- [ ] **Todos os atores** da 2.3 fora da fronteira, com o sistema externo de mensagens, de preferência, do lado direito
- [ ] **Todos os casos de uso** do sistema, e não apenas os descritos; os descritos com o ID (ex.: *UC01 Agendar Consulta*)
- [ ] Nomes **idênticos** aos das descrições, sem textos cortados
- [ ] **Pelo menos um «include» e um «extend»**, com o «extend» saindo da **extensão para o caso de uso base**
- [ ] Associação ator–caso de uso é **linha simples** (sem seta e sem triângulo de generalização)
- [ ] Legenda: `\caption{Diagrama de Caso de Uso --- Sistema de Agendamento de Consultório Médico}`
- [ ] Imagem com resolução suficiente para que o texto fique legível no PDF

---

### Passo 3 — Monte o Quadro de Correções

Na seção **Anexos** do SRS, crie o **Anexo A — Quadro de Correções**. Ele é o registro do que mudou entre a versão avaliada e a versão 3.0, e é por ele que a correção vai começar.

Para **cada ponto** apontado na sua devolutiva (Atividade 01 e Atividade 02), preencha uma linha:

| Nº | Atividade | Apontamento da devolutiva | Seção(ões) alterada(s) | O que foi feito |
|:--:|:---------:|:--------------------------|:----------------------:|:----------------|
| 1 | Atv 01 | Faltam as subseções 1.1 a 1.5 da Introdução | 1.1 a 1.5 | Subseções criadas e preenchidas; referências no padrão ABNT |
| 2 | Atv 02 | Diagrama sem «extend» | 4.2 | Incluído «extend» de *Enviar Lembrete* para *UC01 Agendar Consulta* |
| 3 | Atv 02 | "Sistema" como ator no UC03 | 2.3, 4.1, 4.2 | Ator substituído por *Serviço de Mensagens*, também acrescentado à 2.3 |

- Liste também as correções que você fez por conta própria a partir do **checklist** (marque a coluna *Atividade* como **Checklist**)
- Se algum apontamento **não** foi corrigido, registre-o e explique o motivo
- Seja específico: *"Corrigi os RNF"* não é aceito; *"RNF01: métrica alterada de 15 s para 2 s no percentil 95"* é

---

## ERROS COMUNS — EVITE!

| Erro | Exemplo | Como corrigir |
|:-----|:--------|:--------------|
| Corrigir só o que foi comentado e deixar o resto inconsistente | Renomear o ator no diagrama e esquecer a 2.3 | Toda alteração de ator, RF ou UC deve ser propagada para **todas** as seções que o citam |
| Entregar o mesmo PDF da etapa anterior | Arquivo idêntico ao já avaliado | A versão 3.0 precisa conter as correções e o Quadro de Correções |
| Figura do PDF diferente do projeto Papyrus | Diagrama feito em outra ferramenta e o Papyrus só no .zip | Exporte do Papyrus e insira **essa** imagem no SRS |
| Seções não cobradas esquecidas no documento | Backlog com "Como Gestor, quero cadastrar um imóvel" | Remova as seções de Backlog, Matriz de Rastreabilidade e Glossário |
| Quadro de Correções genérico | "Arrumei os casos de uso" | Indique **qual** caso de uso, **qual** fluxo e **o que** mudou |
| Novo requisito sem rastreabilidade | RF13 criado e não citado em nenhum UC | Todo RF novo aparece em algum caso de uso ou no diagrama |

---

## INSTRUÇÕES IMPORTANTES

- ✓ O trabalho deve ser entregue **individualmente**
- ✓ **Formato da entrega:**
  - o **SRS completo em .pdf** (seções 1 a 4 e Anexo A — Quadro de Correções), gerado no Overleaf
  - o **projeto LaTeX em .zip** (*Menu → Download → Source*)
  - o **projeto Papyrus em .zip**, com os arquivos `.di`, `.notation` e `.uml` (e `.aird`, se houver)
- ✓ Os **três arquivos são obrigatórios**: sem o projeto LaTeX ou sem o projeto Papyrus, a entrega fica incompleta
- ✓ Utilize **obrigatoriamente o [template](SRS.zip)** fornecido, no mesmo projeto das etapas anteriores
- ✓ Os diagramas devem ser feitos **obrigatoriamente no Eclipse Papyrus**
- ✓ **Não é permitido** copiar trabalhos de colegas
- ✓ **Utilize a terminologia apropriada** da engenharia de software
- ✓ Esta é a **versão final** do SRS na disciplina: confira o documento inteiro com o checklist antes de entregar

---

## REFERÊNCIAS

- **Sommerville, I.** (2018). *Engenharia de Software*. 10ª edição. Pearson.
- **Pressman, R. S.** (2010). *Engenharia de Software: uma abordagem profissional*. McGraw-Hill.
- **IEEE Std 830-1998.** *IEEE Recommended Practice for Software Requirements Specifications*.
- **Guedes, G. T. A.** (2018). *UML 2: uma abordagem prática*. 3ª edição. Novatec.
- **Cockburn, A.** (2005). *Escrevendo casos de uso eficazes*. Bookman.

---
