# HealthFlow — Regras de Negócio

**Versão:** 0.1

**Status:** Em validação

**Módulo:** Gestão de Equipes CNES

## 1. Objetivo

Documentar as regras utilizadas na importação,

comparação, classificação e validação das equipes.

As regras administrativas e normativas deverão

ser avaliadas independentemente.

## 2. Regras gerais

| Código | Regra |
| --- | --- |
| RN-001 | Identificar estabelecimentos pelo CNES. |
| RN-002 | Identificar equipes pelo INE. |
| RN-003 | Identificar profissionais, CBOs e cargas horárias. |
| RN-004 | Não presumir identidade quando houver registros ambíguos. |
| RN-005 | Organizar os registros por competência. |
| RN-006 | Identificar entradas e saídas de profissionais. |
| RN-007 | Identificar alterações de CBO e carga horária. |
| RN-008 | Impedir duplicidade de registros. |
| RN-009 | Preservar observações administrativas. |
| RN-010 | Exigir revisão antes de consolidar alterações. |

## 3. Classificação administrativa

### Completa

Equipe que atende aos requisitos administrativos

de composição e carga horária.

### Mínima

Equipe que possui composição básica, mas não

atinge todos os requisitos administrativos.

### Incompleta

Equipe que não atende aos requisitos essenciais

de composição definidos para sua modalidade.

### Inativa

Equipe confirmada como desativada ou não utilizada.

### A confirmar

Equipe cuja situação não pode ser determinada

com os dados disponíveis.

Na exportação para a diretoria, as classificações

Mínima e Incompleta serão apresentadas como Mínima.

Equipes inativas não deverão gerar alertas de

composição.

## 4. Regras administrativas por tipo de equipe

As regras desta seção representam critérios

operacionais levantados durante o planejamento.

Não devem ser interpretadas como confirmação

de regularidade perante o Ministério da Saúde.

### 4.1 eSF — Código 70

| Requisito | Carga horária |
| --- | --- |
| Médico | 40h |
| Enfermeiro | 40h |
| Técnico ou auxiliar de enfermagem | 40h |
| Total da equipe | 200h |

- Deve existir pelo menos um profissional de

  cada categoria obrigatória com 40h.

- Profissionais adicionais podem possuir

  cargas horárias inferiores.

- ACS não é obrigatório na avaliação

  administrativa geral do setor.

- Exigências normativas e exceções relativas

  aos ACS serão avaliadas separadamente.

Classificação:

- Completa: composição obrigatória atendida

  e carga horária total igual ou superior a 200h.

- Mínima: composição obrigatória atendida,

  mas carga horária total inferior a 200h.

- Incompleta: ausência de categoria obrigatória

  ou carga individual obrigatória não atendida.

### 4.2 eSB — Código 71

| Requisito | Carga horária |
| --- | --- |
| Cirurgião-dentista | 40h |
| Auxiliar em saúde bucal | 40h |
| Total da equipe | 80h |

Classificação administrativa:

- Completa: composição e cargas atendidas.

- Mínima: categorias presentes, mas carga

  horária obrigatória insuficiente.

- Incompleta: ausência de categoria obrigatória.

A substituição por técnico em saúde bucal e

as modalidades diferenciadas deverão ser

validadas conforme as regras aplicáveis.

### 4.3 eMulti — Código 72

Parâmetros preliminares:

| Modalidade | CH mínima | Limite por categoria |
| --- | --- | --- |
| Estratégica | 100h | 40h |
| Complementar | 200h | 80h |
| Ampliada | 300h | 120h |

Carga horária individual de referência:

- Médicos: mínimo de 10h.

- Demais profissionais: mínimo de 20h.

Profissionais abaixo da carga horária mínima

deverão ser sinalizados.

Na avaliação administrativa, as horas de

profissionais abaixo do mínimo não deverão

compor a carga horária válida.

O tratamento de horas excedentes por categoria

deverá ser confirmado na documentação oficial.

A relação de CBOs autorizados, as modalidades

e as equipes vinculadas deverão ser validadas.

### 4.4 EMAD I — Código 22

| Categoria | CH mínima acumulada |
| --- | --- |
| Médicos | 40h |
| Enfermeiros | 60h |
| Técnicos de enfermagem | 120h |
| Fisioterapeuta ou assistente social | 30h |
| Total | 250h |

As cargas horárias poderão ser distribuídas

entre profissionais da mesma categoria,

respeitando os requisitos individuais aplicáveis.

A ausência de categoria obrigatória caracteriza

equipe incompleta.

A insuficiência de horas, com as categorias

obrigatórias presentes, caracteriza equipe mínima.

### 4.5 EMAP — Código 23

- Mínimo de três profissionais elegíveis.

- Carga horária total mínima de 90h.

- Profissionais podem pertencer à mesma categoria,

  desde que sejam elegíveis.

- Validar os CBOs autorizados.

- Validar a carga horária individual aplicável.

A carga horária individual de referência

levantada é de 20h, sujeita à confirmação

normativa definitiva.

### 4.6 eCR — Código 73

Equipe de Consultório na Rua.

A composição deverá considerar a modalidade,

as categorias profissionais e as cargas horárias.

Existem requisitos administrativos específicos

que deverão ser configuráveis por equipe.

A modalidade e os critérios normativos

permanecem pendentes de validação definitiva.

### 4.7 eAPP — Código 74

Equipe de Atenção Primária Prisional.

O sistema deverá considerar:

- Modalidade da equipe.

- Categorias profissionais obrigatórias.

- Carga horária individual.

- Carga horária por categoria.

- Composição mínima.

Os parâmetros definitivos dependem da

consolidação das normativas aplicáveis.

### 4.8 Demais tipos de equipe

| Código | Tipo |
| --- | --- |
| 08 | EMSI |
| 46 | EMAD II |
| 47 | ECD |
| 75 | eMAESM |
| 76 | eAP |
| 77 | EMAP-R |

O catálogo é preliminar e deverá ser conferido

com as tabelas oficiais vigentes.

O sistema deverá permitir cadastrar novos

tipos e modalidades sem depender de alterações

no código para parâmetros já suportados.

## 5. Afastamentos e desligamentos

| Código | Regra |
| --- | --- |
| RN-024 | Preservar observações administrativas. |
| RN-025 | Permitir registrar afastamentos e licenças. |
| RN-026 | Preservar o histórico dos afastamentos. |
| RN-027 | Contabilizar administrativamente a CH dos profissionais afastados que permanecem vinculados. |
| RN-028 | Desconsiderar a CH após desligamento efetivo da equipe. |

Licenças, férias e afastamentos sem desligamento

não alteram automaticamente a classificação

administrativa.

## 6. Validação de CBOs

| Código | Regra |
| --- | --- |
| RN-029 | Validar CBO conforme tipo e modalidade. |
| RN-030 | Sinalizar CBOs não autorizados. |
| RN-031 | Versionar tabelas de CBOs por vigência. |
| RN-032 | Preservar regras de competências anteriores. |
| RN-033 | Sinalizar excesso de CH por categoria. |
| RN-034 | Validar equipes vinculadas quando aplicável. |
| RN-035 | Não excluir automaticamente registros irregulares. |

## 7. Avaliação normativa

| Código | Regra |
| --- | --- |
| RN-036 | Separar avaliação administrativa da normativa. |
| RN-037 | Identificar a modalidade da equipe. |
| RN-038 | Considerar exceções normativas. |
| RN-039 | Classificar como inconclusiva quando faltarem informações essenciais. |
| RN-040 | Não alterar a classificação administrativa exclusivamente por divergência normativa. |

A carga horária registrada no estabelecimento

não deverá ser presumida como exclusiva

de determinada equipe.

## 8. Monitoramento de irregularidades

- Registrar a primeira competência irregular.

- Contabilizar competências consecutivas.

- Emitir alertas preventivos.

- Identificar irregularidades persistentes.

- Encerrar a contagem após regularização comprovada.

- Preservar o histórico das ocorrências.

Os prazos de alerta deverão ser configuráveis

conforme o tipo de equipe e a irregularidade.

O sistema não deverá afirmar perda efetiva

de financiamento sem informação suficiente.

## 9. Gerenciamento dinâmico de normativas

- Permitir cadastro manual de regras.

- Permitir importação de regras via JSON.

- Disponibilizar prompt padronizado.

- Validar estrutura e consistência dos dados.

- Registrar a fonte oficial e a vigência.

- Simular o impacto antes da aprovação.

- Exigir revisão administrativa.

- Preservar versões anteriores.

- Permitir reversão auditável de atualizações.

O sistema não dependerá de APIs de

inteligência artificial.

A interpretação de documentos poderá ocorrer

externamente, utilizando ferramentas gratuitas.

Condições não suportadas pelo motor de regras

deverão ser rejeitadas ou encaminhadas para

implementação futura.

## 10. Retenção de dados

Política inicial proposta:

- Manter as últimas três competências detalhadas.

- Manter histórico resumido de pelo menos

  doze competências.

- Preservar irregularidades ainda abertas.

- Utilizar backups rotativos.

- Respeitar a política de retenção institucional.

## 11. Segurança e privacidade

- Não publicar dados pessoais no repositório.

- Utilizar dados fictícios nos testes.

- Não armazenar credenciais no código.

- Registrar alterações relevantes para auditoria.

### 11.1 Controle de acesso

| Código | Regra |
| --- | --- |
| RN-041 | Disponibilizar duas contas individuais. |
| RN-042 | Permitir autenticação por seleção de conta e senha. |
| RN-043 | Conceder acesso integral ao Administrador. |
| RN-044 | Restringir a conta Faturamento ao módulo de faturamento. |
| RN-045 | Restringir alterações de normativas CNES ao Administrador. |
| RN-046 | Validar permissões no back-end. |
| RN-047 | Registrar o responsável por cada operação auditada. |
| RN-048 | Não permitir cadastro público de usuários. |
| RN-049 | Apresentar somente os módulos autorizados para cada conta. |

## 12. Pendências normativas

- [ ] Validar o catálogo oficial de equipes.

- [ ] Consolidar os CBOs permitidos.

- [ ] Confirmar cargas horárias individuais.

- [ ] Confirmar modalidades e exceções.

- [ ] Validar limites de carga horária das eMulti.

- [ ] Validar regras de composição das eCR.

- [ ] Validar regras de composição das eAPP.

- [ ] Confirmar critérios de suspensão de recursos.

- [ ] Cruzar integralmente os documentos de referência.

- [ ] Registrar fontes oficiais e respectivas vigências.

Nenhuma regra normativa pendente deverá ser

tratada como definitivamente validada.

## 13. Histórico de versões

| Versão | Descrição |
| --- | --- |
| 0.1 | Consolidação inicial das regras de negócio. |
