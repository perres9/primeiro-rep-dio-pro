# Estudos e Projetos Práticos - Qualidade de Software e Automação

Este repositório reúne os projetos práticos, artefatos de documentação e suítes de testes desenvolvidos ao longo das minhas formações na DIO PRO, com foco em Engenharia de Qualidade (QA) e automação End-to-End.

O objetivo é documentar minha evolução técnica de forma estruturada, aplicando boas práticas de versionamento, escrita de cenários de teste e organização de código.

## Trilhas em Andamento

### Formação Quality Assurance (QA) Experience
Foco em fundamentos de teste de software, ciclo de vida de defeitos, planejamento de testes, análise de requisitos e escrita de cenários orientados a comportamento.
* **Artefatos produzidos:** Planos de teste, matrizes de rastreabilidade, reportes de bugs e especificações em BDD (Gherkin).
* **Diretório:** `/01-fundamentos-qa`

### Formação Automação de Testes com Cypress
Desenvolvimento de suítes de testes automatizados End-to-End (E2E) e validação de APIs para aplicações web.
* **Stack utilizada:** JavaScript/TypeScript, Cypress, Node.js.
* **Foco técnico:** Seletores resilientes, interceptação de requisições de rede (`cy.intercept`), comandos customizados e redução de flakiness.
* **Diretório:** `/02-automacao-cypress`

## Padrão de Organização e Commits

Para manter o histórico legível e rastreável, adoto o padrão Conventional Commits nas alterações deste repositório:
* `feat:` adição de novos projetos, suítes de teste ou artefatos de QA
* `docs:` atualização de documentação, planos de teste ou resumos técnicos
* `fix:` correção de scripts de automação ou ajustes em cenários existentes
* `refactor:` melhoria na estrutura dos testes sem alteração de comportamento

## Como Executar os Projetos de Automação

Os projetos de código possuem seu próprio `package.json` e instruções específicas dentro de suas respectivas pastas. Para executar uma suíte localmente:

1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/estudos-qa-e-automacao.git](https://github.com/seu-usuario/estudos-qa-e-automacao.git)
