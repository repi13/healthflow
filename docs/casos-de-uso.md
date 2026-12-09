# HealthFlow — Casos de Uso

**Versão:** 0.2

**Status:** Em desenvolvimento

**Módulo:** Gestão de Equipes CNES e funcionalidades gerais

## 1. Atores

### Administrador

Possui acesso integral ao HealthFlow.

- Gestão de equipes CNES.

- Conferência de faturamento.

- Gerenciamento de normativas.

- Configurações gerais.

- Auditoria e histórico de operações.

Perfil interno: ROLE_ADMIN.

Identificador interno: admin.

### Faturamento

Possui acesso exclusivo ao módulo de

conferência de faturamento.

Não possui acesso à gestão CNES, às normativas

CNES ou às configurações administrativas gerais.

Perfil interno: ROLE_FATURAMENTO.

Identificador interno: faturamento.

### Sistema

Responsável pelas operações automatizadas,

validações, monitoramento e aplicação das

regras configuradas.

## 2. UC-001 — Autenticar usuário

**Ator:** Administrador ou Faturamento.

**Pré-condição:** Conta previamente configurada.

**Fluxo principal:**

1. Acessar a tela de login.

2. Visualizar as contas Administrador e Faturamento.

3. Selecionar a conta desejada.

4. Informar somente a senha.

5. Validar a autenticação.

6. Identificar o perfil de acesso.

7. Iniciar uma sessão autenticada.

8. Redirecionar para a área autorizada.

**Fluxo alternativo:**

- Senha inválida: negar acesso.

- Tentativas excessivas: aplicar proteção.

- Troca de conta: retornar ao seletor.

- Acesso não autorizado: negar solicitação.

**Pós-condição:** Usuário autenticado com acesso

exclusivo às funcionalidades autorizadas.

Não haverá cadastro público de usuários.

## 3. UC-002 — Realizar importação inicial

**Ator:** Administrador.

**Fluxo principal:**

1. Selecionar a competência.

2. Importar o relatório CNES em formato RTF.

3. Importar a planilha administrativa em formato XLSX.

4. Validar os arquivos.

5. Extrair os registros.

6. Identificar estabelecimentos pelo CNES.

7. Identificar equipes pelo INE.

8. Identificar profissionais, CBOs e cargas horárias.

9. Apresentar inconsistências.

10. Solicitar revisão.

11. Consolidar a base inicial.

**Fluxo alternativo:**

- Arquivo inválido: interromper processamento.

- Identificação ambígua: solicitar conferência.

- Registro duplicado: sinalizar inconsistência.

- Falha de importação: preservar os dados existentes.

## 4. UC-003 — Comparar competências

**Ator:** Administrador.

**Pré-condição:** Existência de uma base anterior.

**Fluxo principal:**

1. Selecionar a nova competência.

2. Importar o relatório CNES atualizado.

3. Validar e extrair os registros.

4. Comparar com a base anterior.

5. Identificar alterações.

6. Apresentar os resultados para revisão.

**Alterações identificadas:**

- Entrada de profissionais.

- Saída de profissionais.

- Alteração de CBO.

- Alteração de carga horária.

- Possível mudança de equipe.

- Inclusão de equipes.

- Equipes ausentes no novo relatório.

O sistema não deverá presumir o motivo

administrativo de uma alteração.

## 5. UC-004 — Identificar entrada de profissional

**Ator:** Administrador.

**Fluxo principal:**

1. Identificar novo vínculo na equipe.

2. Apresentar os dados do profissional.

3. Validar CBO e carga horária.

4. Solicitar confirmação.

5. Atualizar a composição da equipe.

6. Recalcular a classificação.

7. Registrar a alteração no histórico.

## 6. UC-005 — Identificar saída de profissional

**Ator:** Administrador.

**Fluxo principal:**

1. Identificar ausência ou encerramento do vínculo.

2. Apresentar os dados anteriores.

3. Solicitar confirmação do desligamento.

4. Atualizar a composição da equipe.

5. Recalcular sua classificação.

6. Preservar o histórico.

A ausência no relatório não deverá provocar

exclusão automática do registro.

## 7. UC-006 — Identificar mudança de equipe

**Ator:** Administrador.

**Fluxo principal:**

1. Identificar saída de uma equipe.

2. Identificar possível entrada em outra equipe.

3. Verificar a correspondência do profissional.

4. Apresentar a possível mudança.

5. Solicitar confirmação.

6. Atualizar os vínculos envolvidos.

7. Recalcular a classificação das equipes.

8. Registrar a alteração no histórico.

A mudança não deverá ser automaticamente

interpretada como transferência administrativa.

## 8. UC-007 — Identificar alteração de carga horária

**Ator:** Administrador.

**Fluxo principal:**

1. Comparar a carga horária anterior e atual.

2. Apresentar a diferença.

3. Validar a carga horária aplicável à equipe.

4. Solicitar confirmação.

5. Recalcular a classificação.

6. Registrar a alteração no histórico.

A carga horária registrada no estabelecimento

não deverá ser presumida como exclusiva

de determinada equipe.

## 9. UC-008 — Registrar licença ou afastamento

**Ator:** Administrador.

**Fluxo principal:**

1. Selecionar o profissional.

2. Registrar a observação administrativa.

3. Preservar o vínculo existente.

4. Manter a carga horária administrativa.

5. Registrar a alteração no histórico.

O afastamento não deverá ser interpretado

automaticamente como desligamento.

## 10. UC-009 — Validar composição da equipe

**Ator:** Administrador.

**Fluxo principal:**

1. Identificar o tipo e a modalidade da equipe.

2. Selecionar as regras aplicáveis à competência.

3. Validar categorias profissionais.

4. Validar os CBOs.

5. Validar as cargas horárias.

6. Calcular a classificação administrativa.

7. Realizar avaliação normativa independente.

8. Apresentar irregularidades e justificativas.

**Classificações administrativas:**

- Completa.

- Mínima.

- Incompleta.

- Inativa.

- A confirmar.

**Fluxo alternativo:**

- Modalidade desconhecida: sinalizar pendência.

- Regra indisponível: informar avaliação inconclusiva.

- Dados insuficientes: solicitar conferência.

A avaliação administrativa não deverá ser

confundida com a regularidade normativa federal.

## 11. UC-010 — Monitorar irregularidades

**Ator:** Administrador ou sistema.

**Fluxo principal:**

1. Identificar uma irregularidade.

2. Registrar a competência inicial.

3. Verificar competências posteriores.

4. Identificar persistência.

5. Emitir alertas conforme as regras aplicáveis.

6. Apresentar o histórico da ocorrência.

Competências ausentes não deverão ser

automaticamente consideradas irregulares.

O sistema não deverá afirmar suspensão

efetiva de recursos sem comprovação.

## 12. UC-011 — Identificar regularização

**Ator:** Administrador ou sistema.

**Fluxo principal:**

1. Identificar equipe anteriormente irregular.

2. Aplicar as regras de validação.

3. Identificar possível regularização.

4. Solicitar confirmação quando necessária.

5. Encerrar a ocorrência regularizada.

6. Preservar o histórico.

7. Atualizar os indicadores.

## 13. UC-012 — Gerenciar equipes inativas

**Ator:** Administrador.

**Fluxo principal:**

1. Identificar equipe sem profissionais ou ausente.

2. Sinalizar necessidade de conferência.

3. Solicitar confirmação da situação.

4. Registrar a situação administrativa.

5. Atualizar os indicadores.

6. Preservar o histórico da equipe.

Uma equipe vazia não deverá ser considerada

automaticamente inativa.

Equipes confirmadas como inativas não deverão

gerar alertas de composição.

## 14. UC-013 — Consolidar alterações

**Ator:** Administrador.

**Fluxo principal:**

1. Revisar as alterações identificadas.

2. Resolver ou sinalizar inconsistências.

3. Confirmar os registros.

4. Atualizar a base interna.

5. Registrar a competência.

6. Registrar a operação para auditoria.

**Fluxo alternativo:**

- Alterações rejeitadas: preservar a base anterior.

- Falha de processamento: impedir atualização parcial.

O sistema não realizará alterações diretamente

no CNES ou em outros sistemas oficiais.

## 15. UC-014 — Exportar planilha administrativa

**Ator:** Administrador.

**Fluxo principal:**

1. Selecionar a competência.

2. Consultar os registros consolidados.

3. Aplicar o modelo de exportação.

4. Organizar os registros por estabelecimento.

5. Preservar as observações administrativas.

6. Gerar o arquivo XLSX.

7. Disponibilizar o arquivo para download.

Equipes mínimas e incompletas deverão ser

apresentadas como mínimas na exportação

administrativa.

## 16. UC-015 — Consultar dashboard CNES

**Ator:** Administrador.

**Fluxo principal:**

1. Acessar o módulo de gestão CNES.

2. Selecionar a competência.

3. Consultar os indicadores.

4. Visualizar a situação das equipes.

5. Consultar irregularidades.

6. Filtrar por estabelecimento ou tipo de equipe.

7. Acessar os detalhes dos registros.

A conta Faturamento não poderá acessar

o dashboard CNES.

## 17. UC-016 — Atualizar regra manualmente

**Ator:** Administrador.

**Fluxo principal:**

1. Selecionar a regra.

2. Informar os novos parâmetros.

3. Registrar a fonte oficial.

4. Informar a vigência.

5. Validar a alteração.

6. Simular o impacto.

7. Revisar e aprovar.

8. Criar uma nova versão.

9. Registrar a operação para auditoria.

**Fluxo alternativo:**

- Parâmetros inválidos: rejeitar alteração.

- Fonte ausente: impedir aprovação.

- Alteração rejeitada: preservar a regra anterior.

## 18. UC-017 — Importar normativa via JSON

**Ator:** Administrador.

**Fluxo principal:**

1. Consultar o prompt padronizado.

2. Interpretar a normativa externamente.

3. Obter o JSON estruturado.

4. Importar o conteúdo.

5. Validar estrutura e consistência.

6. Comparar com as regras existentes.

7. Verificar fontes e vigências.

8. Simular o impacto.

9. Revisar as alterações.

10. Aprovar a nova versão.

11. Registrar a operação para auditoria.

**Fluxo alternativo:**

- JSON inválido: rejeitar importação.

- Fonte ausente: impedir aprovação.

- Condição não suportada: sinalizar limitação.

- Alteração rejeitada: preservar a regra anterior.

Não haverá dependência de serviços pagos

de inteligência artificial.

A aprovação humana será obrigatória.

## 19. UC-018 — Reverter atualização normativa

**Ator:** Administrador.

**Fluxo principal:**

1. Consultar o histórico de versões.

2. Selecionar uma versão anterior.

3. Visualizar as diferenças.

4. Simular o impacto da reversão.

5. Confirmar a operação.

6. Registrar uma nova versão.

7. Preservar o histórico de alterações.

8. Registrar a operação para auditoria.

A reversão não deverá apagar versões anteriores.

## 20. UC-019 — Encerrar sessão ou trocar conta

**Ator:** Administrador ou Faturamento.

**Fluxo principal:**

1. Selecionar a opção de sair ou trocar conta.

2. Invalidar a sessão atual.

3. Retornar à tela de seleção de contas.

4. Selecionar a conta desejada.

5. Exigir nova autenticação para acessar o sistema.

**Fluxo alternativo:**

- Sessão expirada por inatividade: retornar

  à tela de autenticação.

A troca de conta não deverá permitir acesso

sem validação da senha correspondente.

## 21. UC-020 — Aplicar política de retenção

**Ator:** Administrador ou sistema.

**Fluxo principal:**

1. Identificar competências armazenadas.

2. Verificar a política de retenção.

3. Preservar as competências detalhadas exigidas.

4. Preservar os resumos históricos.

5. Preservar irregularidades abertas.

6. Aplicar a política aos dados elegíveis.

7. Registrar a operação.

**Política inicial proposta:**

- Manter as últimas três competências detalhadas.

- Manter pelo menos doze competências resumidas.

- Preservar irregularidades ainda abertas.

- Utilizar backups rotativos.

A exclusão de dados deverá respeitar as

obrigações legais e institucionais aplicáveis.

## 22. UC-021 — Controlar acesso aos módulos

**Ator:** Administrador, Faturamento ou sistema.

**Pré-condição:** Usuário autenticado.

**Fluxo principal:**

1. Identificar o perfil da conta autenticada.

2. Verificar as permissões correspondentes.

3. Apresentar somente os módulos autorizados.

4. Validar cada solicitação no back-end.

5. Permitir operações autorizadas.

6. Negar operações não autorizadas.

**Permissões:**

| Funcionalidade | Administrador | Faturamento |
| --- | --- | --- |
| Gestão CNES | Sim | Não |
| Conferência de faturamento | Sim | Sim |
| Normativas CNES | Sim | Não |
| Configurações gerais | Sim | Não |
| Auditoria geral | Sim | Não |

**Fluxo alternativo:**

- Acesso direto a uma URL restrita: negar acesso.

- Solicitação não autorizada à API: negar acesso.

- Sessão inválida: exigir autenticação.

A ocultação de funcionalidades no front-end

não substitui a autorização no back-end.

## 23. UC-022 — Consultar histórico e auditoria

**Ator:** Administrador.

**Fluxo principal:**

1. Acessar a área de histórico e auditoria.

2. Selecionar os filtros desejados.

3. Consultar as operações registradas.

4. Identificar a conta responsável.

5. Consultar a data e o horário da operação.

6. Visualizar os detalhes da alteração.

Os registros de auditoria deverão ser

protegidos contra alterações não autorizadas.

## 24. Módulo de conferência de faturamento

Os casos de uso específicos deste módulo

serão detalhados em uma etapa posterior.

O módulo deverá respeitar os mesmos princípios

de segurança, privacidade e rastreabilidade.

As contas Administrador e Faturamento

possuirão acesso a este módulo.

## 25. Restrições gerais

- Disponibilizar duas contas previamente configuradas.

- Utilizar senhas individuais.

- Não permitir cadastro público.

- Não disponibilizar gerenciamento de usuários

  pela interface.

- Não permitir criação de perfis personalizados.

- Não armazenar credenciais no código-fonte.

- Validar permissões diretamente no back-end.

- Utilizar dados fictícios nos testes e demonstrações.

- Não publicar dados pessoais no repositório.

- Não tratar normativas pendentes como validadas.

## 26. Histórico de versões

| Versão | Descrição |
| --- | --- |
| 0.1 | Consolidação inicial dos casos de uso. |
| 0.2 | Definição das duas contas, login por seleção de conta, restrições de acesso e atualização dos casos de uso. |
