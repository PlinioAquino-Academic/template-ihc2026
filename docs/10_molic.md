# Entrega 10 — MoLIC

**Data:** 29/11/2026
**Status:** 🟩
**Responsabilidade:** 1 solução completa por integrante

## Objetivo da atividade

Modelar a interação como uma **conversa entre usuário e preposto do designer**, oferecendo visão global dos caminhos que permitem ao usuário atingir seus objetivos — incluindo alternativas e rupturas relevantes. MoLIC não deve ser reduzida a um fluxograma de telas.

> Use a **notação MoLIC ensinada na disciplina**. Este template foca critérios de qualidade e não substitui a legenda/notação apresentada em aula.

## Atenção a TCCs sem interface original

O MoLIC não modela o algoritmo por dentro. Ele modela a **conversa de interação necessária para que uma pessoa use a contribuição**.

Exemplos de conversas:

- usuário escolhe dados/parâmetros → sistema valida → usuário inicia análise → sistema comunica processamento → usuário interpreta resultado;
- usuário consulta histórico → refina filtros → abre execução → compara com outra;
- administrador seleciona perfil → altera permissão → sistema comunica consequências → administrador confirma/cancela;
- analista recebe alerta → examina evidências → classifica ocorrência → registra decisão.

Modele também rupturas plausíveis: entrada inválida, falha de processamento, ausência de resultado, permissão insuficiente, filtro sem resultados, conflito de alteração, cancelamento ou necessidade de recuperação.

## M01 — Recuperação de uma mochila perdida

**Autor(a):** Karen Moraes, 221210867
**Cenário de interação de origem:** CI01
**Objetivo(s):** O01 a O09
**Tarefa(s) relacionada(s):** T01, T02 e T03
**Signos relevantes:** categoria, descrição, local do achado, foto, local da perda, data da perda, itens encontrados, nome do usuário, telefone do usuário, comprovante de propriedade, confirmação de registro, confirmação de envio, correspondência do comprovante, notificação da solicitação, minhas solicitações, retorno da solicitação e local de retirada.

### Diagrama

![MoLIC M01](../assets/10_molic/molic.png)

**Fonte editável:** ![MoLIC M01](../assets/10_molic/molic.drawio)


### Leitura do diagrama

Explique em texto o caminho principal e pelo menos os caminhos alternativos/rupturas mais importantes.

#### Caminho principal

1. Lucas (P02) acessa a cena Inicio, seleciona 'Registrar Item Encontrado', preenche as informações do item e recebe a confirmação do registro
2. Camila (P01) acessa a cena Inicio, informa os criterios de busca, consulta os resultados e os detalhes do item, preenche a solicitação de recuperação e recebe a confirmação de envio
3. Marina (P03) acessa a cena Verificar Propriedade do Item, examina o comprovante de propriedade e registra o resultado da verificação
4. Camila (P01) acessa novamente o aplicativo, acompanha sua solicitação, consulta o retorno e o local de retirada do item, encerrando a interação

#### Alternativas e rupturas

| Situação | Onde ocorre | Como o usuário percebe | Caminho de recuperação/saída |
|---|---|---|---|
| Dados do item invalidos | Registrar Item Encontrado | d: corrija os dados do item | Retornar à cena e corrigir as informações |
| Busca sem resultados | Buscar Item Perdido | d: nenhum item foi encontrado | Alterar os critérios e realizar uma nova busca |
| Dados da solicitação invalidos | Registrar Solicitação de Recuperação | d: corrija os dados da solicitação | Retornar à cena, corrigir os dados e enviar novamente |
| Falha no registro da verificação | Verificar Propriedade do Item | d: não foi possível registrar informações | Retornar à cena e tentar confirmar novamente |
| Retorno ao início | Acesso ubiquo | u: voltar ao início | Retornar à cena Inicio |
| Encerramento da interação | Consultar Detalhes do Item ou Acompanhar Solicitação | u: sair | Seguir para o ponto de encerramento. |

### Checklist específico de modelagem

- [x] Existe **ponto de abertura** coerente com o início do objetivo.
- [x] As **cenas de conversa** representam tópicos/assuntos, não nomes de páginas apenas.
- [x] As transições/falas deixam claro o que o usuário ou o sistema comunica.
- [x] Há **ponto(s) de encerramento** para objetivos concluídos/abandonados quando aplicável.
- [x] Processamentos do sistema estão representados conforme a notação adotada em aula, sem “inventar” fala do usuário.
- [x] Rupturas (breakdowns) relevantes têm feedback e caminho de recuperação, não becos sem saída.
- [x] Acessos ubíquos/atalhos só aparecem quando semanticamente justificáveis.
- [x] O diagrama cobre caminhos alternativos importantes, e não apenas o “happy path”.
- [x] Nomes de objetivos, tópicos e signos são coerentes com a Entrega 9.
- [x] O diagrama é legível em tamanho normal no GitHub.
- [x] O MoLIC representa a conversa usuário–sistema, não o fluxo interno do algoritmo.
- [x] Processamento, filtros, administração, relatórios e históricos incluem retornos/rupturas quando relevantes.

> Repita M02, M03... para todos os integrantes.

## Consolidação da equipe

### Cobertura dos objetivos

| Objetivo | MoLIC que cobre | Lacunas/duplicidades | Decisão |
|---|---|---|---|
| O01 | M01 | {{...}} | {{...}} |

### Preparação para o Figma

Liste os estados/telas que serão necessários **a partir das conversas modeladas**, incluindo feedback, confirmação, erro e recuperação.

## Erros frequentes a evitar

- desenhar apenas caixas com nomes de telas e setas de navegação;
- não modelar falhas, cancelamento, volta ou recuperação;
- usar rótulos genéricos (“Tela 1”, “Processo 2”) sem tópico de conversa;
- criar no Figma fluxos que não existem no MoLIC;
- diagrama sem legenda/fonte editável e com texto ilegível.
