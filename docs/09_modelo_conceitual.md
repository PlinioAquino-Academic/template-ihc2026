# Entrega 9 — Modelo conceitual e design centrado na comunicação

**Data:** 26/11/2026
**Status:** 🟩
**Responsabilidade:** soluções individuais, com consolidação da equipe para mapa de objetivos e esquema de signos.

## Objetivo da atividade

Passar do cenário de problema para uma concepção da interação, explicitando objetivos, tópicos de conversa, falas e signos que a interface deverá comunicar/manipular.

## Transformando resultados técnicos em conceitos compreensíveis

Em TCCs algorítmicos ou orientados a dados, esta entrega deve evitar que a interface exponha apenas estruturas internas do código. Identifique os **conceitos e signos que fazem sentido para o usuário**.

Exemplos:

- `query plan`, custo estimado, recomendação e impacto para um DBA;
- modelo, dataset, versão, execução e métrica para engenheiro de IA;
- período, indicador, grupo, tendência e filtro para gestor/analista;
- alerta, severidade, evidência, responsável e status para analista de segurança.

Se um termo técnico for necessário, modele como será comunicado, explicado e relacionado à tarefa.

Dashboards, relatórios, filtros e CRUDs devem aparecer no modelo conceitual por meio dos **objetivos, signos e conversas** que justificam sua existência.

## 1. Cenários de interação

Para cada cenário de problema, produza uma versão em que a solução já pode ser descrita. **Destaque claramente o texto alterado** em relação ao cenário original.

### CI01 — Informações que não se encontram

**Autor(a):** Karen Natally de Moraes - 221210867
**Origem:** cenário problema C01

Camila (P01) percebe a falta da mochila ao se preparar para sair do campus. Ela lembra de três ambientes visitados, mas não sabe em qual deles estava com a mochila pela última vez.

Lucas (P02) encontra uma mochila em uma área de circulação enquanto vai para outra atividade. **Ele abre o aplicativo de Achados e Perdidos da FEI, clica no botão "Registrar item encontrado", e preenche as informações do achado: Categoria - Acessórios, Descrição - "mochila vermelha da Nike", Local: prédio K. Lucas também clica no botão "Tirar foto", e adiciona uma foto da mochila ao registro. Depois de cadastrar o item, Lucas leva a mochila até o setor de achados e perdidos e entrega a Marina**

**Camila abre o aplicativo de Achados e Perdidos FEI, clica no botão de "Buscar item perdido". Camila digita o prédio K e data de ontem, pois é o ultimo lugar em que se lembra de estar com a mochila. Ela visualiza todos os itens correspondentes a busca, e identifica um item com uma foto da sua mochila. Camila clica no item, e preenche o formulário de recuperação do item, preenche seu nome, seu telefone e uma foto antiga com a mochila.**

**Marina, funcionária do setor de achados e perdidos, recebe a solicitação de recuperação da Camila pelo aplicativo, confere a solicitação e compara o comprovante visualmente com o item encontrado. Marina confirma a correspondência e registra o resultado da análise no aplicativo.**

**Após algumas horas, Camila recebe uma notificação do aplicativo "Temos novidade sobre sua solicitação". Camila abre o app, e clica em "Minhas solicitações", visualiza o retorno sobre o item solicitado e se dirige ao setor de achados e perdidos para retirar o item.**

**Marina entrega a mochila para Camila.**

### Diferenças relevantes

| Alteração | Por que foi necessária | Evidência/artefato que justifica |
|---|---|---|
| Registro do item encontrado pelo aplicativo. | Centralizar as informações e evitar a perda de detalhes sobre o achado. | Entrega 5 — GOMS (T02). |
| Inclusão de uma foto do item encontrado. | Facilitar o reconhecimento do objeto pelo proprietário. | Entrega 5 — GOMS (T02). |
| Busca de itens por local e data. | Reduzir a necessidade de procurar presencialmente nos ambientes visitados. | Entrega 4 — Cenário C01; Entrega 5 — HTA (T01). |
| Formulário de recuperação com nome, telefone e comprovante de propriedade. | Auxiliar na identificação do proprietário e evitar devoluções incorretas. | Entrega 5 — CTT (T03). |
| Notificação e acompanhamento da solicitação pelo aplicativo. | Permitir que o usuário acompanhe o resultado da análise sem precisar se deslocar até o setor. | Entrega 5 — CTT (T03), que prevê o retorno da análise. A notificação específica precisa de evidência complementar. |
| Conferência do comprovante por Marina. | Verificar a correspondência entre o item encontrado e a solicitação de recuperação. | Entrega 5 — CTT (T03). |

## 2. Design centrado na comunicação

**Nome do cenário:** CI01 – Recuperação de uma mochila perdida.

| Tópico > subtópico | Falas e signos envolvidos | Intenção/efeito esperado |
|---|---|---|
| **Registrar item encontrado (Lucas P02)** | U: Encontrei uma **item perdido** no campus e quero registrá-lo. | Iniciar o registro do objeto encontrado. |
| > Informar dados do item | D: Qual é a **categoria**, a **descrição** e o **local** onde encontrou o item?<br>U: É uma mochila vermelha da Nike, encontrada no prédio K. | Fornecer informações para identificação do objeto. |
| > Complementar dados do item | D: Você pode adicionar uma **foto do item** para facilitar sua identificação.<br>U: Vou adicionar uma foto da mochila.<br>D: O **item foi registrado**. | Facilitar o reconhecimento do objeto e confirmar o registro. |
| **Buscar item perdido (Camila P01)** | U: Perdi minha **mochila** e quero encontrá-la. | Iniciar a busca pelo objeto perdido. |
| > Informar critérios de busca | D: Em qual **local** e em qual **data** você acredita ter perdido o item?<br>U: No prédio K, ontem.<br>D: Estes são os **itens encontrados** que correspondem à sua busca. | Restringir os resultados conforme as informações fornecidas. |
| > Examinar itens encontrados | U: Esse **item perdido**, parece ser da minha mochila. Quero saber mais sobre esse item.<br>D: Esta é a **descrição do item** e o **local onde foi encontrado**.<br>U: É a minha mochila. | Permitir o reconhecimento do objeto perdido. |
| **Solicitar recuperação do item (Camila P01)** | U: Quero solicitar a **recuperação do item perdido**, minha mochila. | Iniciar a solicitação de recuperação. |
| > Informar dados da solicitação | D: Qual é o seu **nome**, seu **telefone** e qual **comprovante de propriedade** você pode apresentar?<br>U: Meu nome é Camila. Vou informar meu telefone e enviar uma foto antiga minha com a mochila.<br>D: Sua **solicitação de recuperação** foi enviada. | Fornecer informações para verificar a propriedade do objeto. |
| **Verificar propriedade do item (Marina P03)** | U: Quero consultar a **solicitação de recuperação** da Camila.<br>D: Estes são os **dados da solicitação** e o **comprovante de propriedade** apresentado. | Auxiliar a funcionária na verificação da propriedade. |
| > Examinar comprovante de propriedade | U: O **comprovante de propriedade** corresponde ao objeto encontrado. | Verificar a correspondência antes da devolução física. |
| **Acompanhar solicitação (Camila P01)** | D: Temos uma **novidade sobre sua solicitação**.<br>U: Quero consultar minhas solicitações. | Comunicar uma atualização à usuária. |
| > Consultar retorno da solicitação | D: Consulte o **retorno da solicitação** de recuperação da mochila.<br>U: Vou ao setor de **achados e perdidos** para retirar meu item. | Orientar a usuária sobre a continuidade da recuperação. |


## 3. Mapa de objetivos

Cada integrante apresenta seu mapa e a equipe cria um **mapa consolidado**, eliminando duplicidades e resolvendo conflitos de nomenclatura.

![Mapa consolidado](../assets/09_modelo_conceitual/mapa_objetivos.png)

### Dicionário de objetivos

| ID | Objetivo | Persona(s) | Cenário(s) | Prioridade |
|---|---|---|---|---|
| O01 | Registrar item encontrado | P02 | CI01 | Alta |
| O02 | Preencher informações solicitadas | P02 | CI01 | Alta |
| O03 | Buscar item perdido | P01 | CI01 | Alta |
| O04 | Consultar detalhes do item | P01 | CI01 | Alta |
| O05 | Recuperar item | P01 | CI01 | Alta |
| O06 | Registrar solicitação de recuperação | P01 | CI01 | Alta |
| O07 | Verificar propriedade do item | P03 | CI01 | Alta |
| O08 | Examinar comprovante de propriedade | P03 | CI01 | Alta |
| O09 | Acompanhar solicitação | P01 | CI01 | Média |

## 4. Esquema conceitual de signos

Consolide as informações em **uma tabela única**.

| Grupo | Signo | Origem | Observações/semântica | Tipo de conteúdo | Restrição | Valor padrão | Prevenção | Recuperação |
|---|---|---|---|---|---|---|---|---|
| Item (I) | Item encontrado (I) | domínio | Objeto encontrado no campus | Entidade | — | — | Conferir informações antes do registro | Permitir edição do registro |
| Item (I) | categoria | domínio | Categoria do item encontrado | Texto | — | — | — | — |
| Item (I) | descrição | domínio | Características do item encontrado | Texto | Não nulo | — | Indicar preenchimento obrigatório | Permitir correção da descrição |
| Item (I) | local do achado | domínio | Local onde o item foi encontrado | Texto | Local válido no campus | — | Disponibilizar lista de locais | Permitir alteração do local |
| Item (I) | foto | domínio | Imagem do item encontrado | Imagem | Formato de imagem válido; opcional | — | Exibir prévia da foto | Permitir substituir ou remover a foto |
| Item (I) | confirmação de registro | aplicação | Informação de que o item foi registrado | Texto | — | — | — | — |
| Item (I) | data do achado | domínio | Data em que o item foi encontrado | Data | Não pode ser futura | Data atual | Impedir seleção de datas futuras | Permitir alteração da data |
| Item (I) | contato | domínio | Contato de quem encontrou o item | Texto | Formato válido | — | Validar formato do contato | Permitir correção do contato |
| Item (I) | observações | domínio | Informações complementares sobre o item | Texto | Opcional | — | — | Permitir edição |
| Busca (B) | local da perda | domínio | Local onde o usuário acredita ter perdido o item | Texto | — | — | — | — |
| Busca (B) | data da perda | domínio | Data em que o usuário acredita ter perdido o item | Data | — | — | — | — |
| Busca (B) | itens encontrados | aplicação | Itens correspondentes aos critérios de busca informados | Lista de I | — | — | — | — |
| Formulário (F) | solicitação de recuperação (F) | aplicação | Solicitação de recuperação de um item perdido | Entidade | Campos obrigatórios preenchidos | — | Validar campos antes do envio | Permitir correção dos campos |
| Formulário (F) | Item encontrado (I) | domínio | Item cuja recuperação foi solicitada | Entidade | — | — | — | — |
| Formulário (F) | Usuário (U) | aplicação | Usuário que solicita a recuperação do item | Entidade | — | — | — | — |
| Formulário (F) | comprovante de propriedade | domínio | Foto apresentada pelo solicitante para comprovar a propriedade do item | Imagem | Não nulo | — | Validar arquivo e exibir prévia | Permitir substituir o comprovante |
| Formulário (F) | confirmação de envio | aplicação | Informação de que a solicitação de recuperação foi enviada | Texto | — | — | — | — |
| Formulário (F) | notificação da solicitação | aplicação | Mensagem que informa uma novidade sobre a solicitação | Texto | Vinculada a uma solicitação | — | Associar a notificação à solicitação correta | Permitir consultar o retorno em Minhas solicitações |
| Formulário (F) | minhas solicitações | aplicação | Solicitações de recuperação realizadas pelo usuário | Lista de F | — | — | — | — |
| Formulário (F) | retorno da solicitação | aplicação | Resultado da análise comunicado ao solicitante | Texto | — | — | — | — |
| Formulário (F) | correspondência do comprovante | domínio | Resultado da comparação entre o comprovante de propriedade e o item encontrado, realizada pela funcionária | Booleano | — | — | — | — |
| Formulário (F) | local de retirada | domínio | Setor de achados e perdidos onde o item será retirado | Texto | — | — | — | — |
| Usuário (U) | Usuário (U) | aplicação | Usuário do aplicativo | Entidade | — | — | Validar dados de identificação | Permitir atualização dos dados |
| Usuário (U) | nome do usuário | domínio | Nome informado no formulário de recuperação | Texto | Não nulo | — | Indicar preenchimento obrigatório | Permitir correção do nome |
| Usuário (U) | telefone do usuário | domínio | Telefone informado no formulário de recuperação | Texto | Telefone válido e não nulo | — | Utilizar máscara de telefone | Permitir correção do telefone |

**Siglas:** I — Item; B — Busca; F — Formulário de recuperação; U — Usuário.
### Regras para os signos

- Use o vocabulário do domínio do usuário.
- Evite duplicar o mesmo conceito com nomes diferentes.
- Diferencie informação fornecida pelo usuário, produzida pelo sistema e derivada do domínio.
- Registre prevenção e recuperação apenas quando fizer sentido; explique as siglas usadas.

## Síntese

Quais objetivos/tópicos/signos deverão necessariamente aparecer nos diagramas MoLIC?
Os diagramas MoLIC da Entrega 10 deverão representar os objetivos de:
- registrar item encontrado
- buscar item perdido
- consultar detalhes do item
- solicitar sua recuperação
- verificar a propriedade
- acompanhar a solicitação

## Checklist

- [x] Cenários de interação mostram alterações em relação aos cenários de problema.
- [x] Cada solução individual identifica autor e cenário de origem.
- [x] Tópicos/falas/signos são coerentes com objetivos do usuário.
- [x] Mapas individuais foram consolidados.
- [x] O esquema de signos está em uma tabela única e sem duplicações conceituais.
- [x] Nomes de objetivos/signos serão reutilizados na Entrega 10.
- [x] Em TCC técnico, signos representam conceitos do domínio compreensíveis ao usuário, não apenas variáveis/estruturas internas.
- [x] Padrões como dashboard, relatório, filtros, administração e CRUD possuem objetivos e signos correspondentes.
- [x] A interface comunica não só o resultado técnico, mas também seu significado para a tarefa.
