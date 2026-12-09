# HealthFlow — Documento Base

**Versão:** 0.2

**Status:** Em desenvolvimento

**Natureza:** Projeto pessoal e educacional

## 1. Objetivo

Desenvolver uma plataforma de automação administrativa

em saúde, aplicando boas práticas de engenharia de

software e segurança da informação.

## 2. Escopo

### Módulo 1 — Gestão de Equipes CNES

- Importação de relatórios RTF e planilhas XLSX.

- Comparação de competências.

- Identificação de alterações nas equipes.

- Validação de composição e carga horária.

- Classificação administrativa e normativa.

- Monitoramento de irregularidades.

- Gerenciamento dinâmico de normativas.

- Exportação de planilhas.

### Módulo 2 — Conferência de Faturamento

- Importação de documentos de prestadores.

- Cruzamento de informações.

- Validação de procedimentos e valores.

- Identificação de divergências.

O segundo módulo será detalhado após o desenvolvimento

do módulo CNES.

## 3. Limites do sistema

- Não realizar alterações nos sistemas oficiais.

- Não importar listas de exoneração.

- Não substituir a análise administrativa humana.

- Não presumir perda de financiamento exclusivamente

  pela classificação administrativa de uma equipe.

## 4. Fluxo operacional

1. Importar os documentos.

2. Extrair e identificar os registros.

3. Comparar com a competência anterior.

4. Aplicar as regras de validação.

5. Apresentar alterações e divergências.

6. Revisar e confirmar as alterações.

7. Atualizar a base interna.

8. Exportar a planilha atualizada.

## 5. Regras de negócio

As regras administrativas e normativas serão

avaliadas independentemente.

Classificações internas:

- Completa.

- Mínima.

- Incompleta.

- Inativa.

- A confirmar.

Na exportação administrativa, equipes mínimas e

incompletas serão apresentadas como mínimas.

Licenças e afastamentos sem desligamento não

reduzem a carga horária administrativa.

CNES e INE serão utilizados para identificar

estabelecimentos e equipes.

A identificação de profissionais sem identificador

único deverá considerar possíveis ambiguidades.

A carga horária no estabelecimento não deverá

ser presumida como exclusiva da equipe.

As regras específicas serão documentadas em

`regras-de-negocio.md`.

## 6. Gerenciamento de normativas

O sistema deverá permitir:

- Cadastro e edição manual de regras.

- Importação de regras em formato JSON.

- Disponibilização de prompt padronizado.

- Validação estrutural e lógica das regras.

- Cadastro de tipos e modalidades de equipes.

- Simulação de impacto das alterações.

- Revisão e aprovação administrativa.

- Versionamento por vigência.

- Histórico e reversão de atualizações.

- Registro das fontes oficiais.

Não haverá integração paga com inteligência

artificial.

A interpretação de documentos poderá ocorrer

externamente, utilizando ferramentas gratuitas.

Regras com condições ainda não suportadas pelo

motor de validação poderão exigir alterações

no código-fonte.

## 7. Retenção de dados

Proposta inicial:

- Manter as últimas três competências detalhadas.

- Manter histórico resumido de pelo menos

  doze competências.

- Preservar o início de irregularidades abertas.

- Utilizar backups rotativos.

- Testar a restauração dos dados.

Os prazos deverão respeitar a política de

retenção aplicável ao ambiente de implantação.

## 8. Arquitetura proposta

Aplicação web modular, com separação entre

front-end, back-end e banco de dados.

### Back-end

- Java 21.

- Spring Boot.

- Spring Security.

- Maven.

- API REST.

- OpenAPI.

- Jackson.

- JSON Schema.

### Front-end

- React.

- TypeScript.

- Vite.

- Tailwind CSS.

### Banco de dados

- PostgreSQL.

- Flyway.

### Ferramentas de desenvolvimento

- IntelliJ IDEA.

- Visual Studio Code.

- DBeaver.

- Docker Desktop.

- PowerShell.

- Figma.

### DevOps e qualidade

- Git e GitHub.

- GitHub Actions.

- Docker Compose.

- SonarCloud.

- JUnit.

- Mockito.

- JaCoCo.

Bibliotecas adicionais serão avaliadas conforme

as necessidades de implementação.

## 9. Segurança e privacidade

- Aplicar princípios da LGPD.
- Implementar autenticação com Spring Security.
- Disponibilizar duas contas individuais.
- Implementar login por seleção de conta e senha.
- Controlar o acesso aos módulos conforme o perfil.
- Validar permissões diretamente no back-end.
- Armazenar senhas utilizando hash seguro.
- Proteger contra tentativas repetidas de login.
- Encerrar sessões por inatividade.
- Proteger credenciais.
- Registrar operações individuais para auditoria.
- Utilizar dados fictícios em testes e demonstrações.
- Não publicar documentos reais ou dados pessoais.
- Manter arquivos sensíveis fora do repositório.

### 9.1 Perfis de acesso

| Conta | Perfil | Acesso |
| --- | --- | --- |
| Administrador | ROLE_ADMIN | Acesso integral |
| Faturamento | ROLE_FATURAMENTO | Apenas conferência de faturamento |

### 9.2 Autenticação

A tela inicial apresentará as duas contas disponíveis.

O usuário deverá selecionar sua conta e informar
somente a senha correspondente.

As contas serão provisionadas durante a configuração
do sistema, sem credenciais fixas no código-fonte.

Não haverá cadastro público, gerenciamento de usuários
pela interface ou criação de perfis personalizados.

## 10. Metodologia de desenvolvimento

- Repositório público.

- Documentação versionada.

- GitHub Issues.

- Conventional Commits.

- Branches por funcionalidade.

- Pull Requests.

- Proteção da branch main.

- Integração contínua.

- Testes automatizados.

- Cobertura mínima de 80% do código novo.

- Verificação de cobertura antes dos Pull Requests.

- Preservação das branches integradas.

- Evidências visuais apenas em marcos relevantes.

## 11. Roadmap

1. Planejamento e requisitos.

2. Repositório e documentação.

3. UX/UI e prototipação no Figma.

4. Arquitetura e ambiente de desenvolvimento.

5. Importação e comparação de dados.

6. Motor de regras e gestão de normativas.

7. Front-end e integração.

8. Segurança, testes e implantação.

9. Módulo de conferência de faturamento.

## 12. Pendências

- Validação integral das normativas oficiais.

- Consolidação dos CBOs permitidos.

- Confirmação das modalidades e exceções.

- Validação dos critérios de suspensão de recursos.

- Cruzamento integral dos documentos de referência.

- Identificação segura de profissionais.

- Definição da política de backups.

- Definição das metas de desempenho.

- Modelagem definitiva do banco de dados.

## 13. Histórico de versões

| Versão | Descrição |
| --- | --- |
| 0.1 | Levantamento inicial de requisitos. |
| 0.2 | Gestão dinâmica de normativas, prototipação, metodologia e reorganização do roadmap. |
