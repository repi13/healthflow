# HealthFlow — Requisitos Não Funcionais

**Versão:** 0.1

**Status:** Em desenvolvimento

## 1. Segurança e privacidade

| Código | Requisito |
| --- | --- |
| RNF-001 | Respeitar os princípios da LGPD. |
| RNF-002 | Implementar autenticação utilizando Spring Security. |
| RNF-003 | Garantir controle de acesso por perfil diretamente no back-end. |
| RNF-004 | Armazenar senhas utilizando hash BCrypt. |
| RNF-005 | Utilizar conexões criptografadas em produção. |

## 2. Confiabilidade e integridade

| Código | Requisito |
| --- | --- |
| RNF-006 | Disponibilizar mecanismos de backup e restauração. |
| RNF-007 | Preservar o histórico conforme a política de retenção. |
| RNF-008 | Prevenir duplicidade de registros. |
| RNF-009 | Garantir a integridade dos dados armazenados. |
| RNF-010 | Apresentar mensagens de erro claras. |

## 3. Usabilidade

| Código | Requisito |
| --- | --- |
| RNF-011 | Disponibilizar interface intuitiva e responsiva. |

## 4. Qualidade e manutenção

| Código | Requisito |
| --- | --- |
| RNF-012 | Utilizar dados fictícios nos testes e demonstrações. |
| RNF-013 | Manter documentação técnica atualizada. |
| RNF-014 | Implementar testes automatizados. |
| RNF-015 | Buscar cobertura mínima de 80% do código novo e aprovação no Quality Gate. |
| RNF-016 | Versionar código-fonte e alterações do banco de dados. |
| RNF-017 | Permitir expansão modular do sistema. |
| RNF-018 | Garantir rastreabilidade das operações auditadas. |

## 5. Requisitos complementares

| Código | Requisito |
| --- | --- |
| RNF-019 | Manter credenciais fora do código-fonte. |
| RNF-020 | Utilizar variáveis de ambiente para configurações sensíveis. |
| RNF-021 | Automatizar verificações de qualidade por integração contínua. |
| RNF-022 | Permitir reprodução do ambiente de desenvolvimento. |
| RNF-023 | Não depender de serviços pagos de inteligência artificial. |
| RNF-024 | Preservar a compatibilidade com versões anteriores das regras. |
| RNF-025 | Validar arquivos antes de processá-los. |
| RNF-026 | Restringir o acesso a documentos importados. |
| RNF-027 | Evitar exposição de dados pessoais em logs. |
| RNF-028 | Considerar princípios de acessibilidade na interface. |
| RNF-029 | Monitorar vulnerabilidades nas dependências. |
| RNF-030 | Garantir que falhas de importação não comprometam os dados existentes. |
| RNF-031 | Proteger contra tentativas repetidas de autenticação. |
| RNF-032 | Encerrar sessões após período de inatividade. |
| RNF-033 | Garantir rastreabilidade individual das operações. |
| RNF-034 | Provisionar contas sem expor credenciais no código-fonte. |

## 6. Metas de desempenho

As metas quantitativas serão definidas após

a análise dos volumes de dados e a realização

dos primeiros testes de desempenho.

Deverão ser considerados:

- Tempo de importação.

- Tempo de comparação entre competências.

- Tempo de resposta da API.

- Tempo de processamento das validações.

- Consumo de memória.

- Capacidade de armazenamento.

## 7. Histórico de versões

| Versão | Descrição |
| --- | --- |
| 0.1 | Consolidação inicial dos requisitos não funcionais. |
