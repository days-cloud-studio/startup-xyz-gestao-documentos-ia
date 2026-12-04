# Startup XYZ — Plataforma de Gestão Inteligente de Documentos com IA

Repositório oficial de arquitetura, documentação técnica, políticas de infraestrutura e entregáveis do projeto **Gestão de Documentos com IA** (Startup XYZ / Days Cloud Studio).

## 🎯 Objetivo do Projeto

Projetar e documentar uma arquitetura escalável, segura e orientada a eventos na **AWS** para ingestão, processamento inteligente (OCR / Extração via IA), indexação e consulta isolada de documentos corporativos, seguindo os **6 Pilares do AWS Well-Architected Framework**.

## 📂 Estrutura do Repositório

```
startup-xyz-gestao-documentos-ia/
├── .github/
│   └── pull_request_template.md   # Template padrão para revisão de Pull Requests
├── apresentacao/                  # Artigo técnico (.docx), slides e roteiro de defesa
├── diagramas/                     # Diagramas oficiais de arquitetura (.drawio e Mermaid .mmd)
├── docs/                          # Documentação funcional, ADRs, regras de negócio e pilares
├── infra/                         # Políticas IAM/STS, esquemas de mensageria e infraestrutura
└── README.md                      # Visão geral e guia de navegação do projeto

```

## 🏗️ Pilares e Diretrizes Arquiteturais

* **Isolamento Multi-tenant & Segurança:** Segregação lógica rigorosa por prefixo `documentos/{sub}/{id}` com políticas de menor privilégio (IAM / STS).

* **Processamento Assíncrono:** Pipeline desacoplado baseado em eventos (EventBridge + SQS/DLQ + AWS Lambda) para resiliência e tolerância a falhas.

* **AWS Well-Architected Framework:** Decisões documentadas sob a ótica de Excelência Operacional, Segurança, Confiabilidade, Eficiência de Performance, Otimização de Custos e Sustentabilidade.

## 🔄 Fluxo de Trabalho e Governança Git

1. **Nunca faça push direto na `main`.** Toda alteração deve partir de uma branch dedicada (`feat/...`, `docs/...`, `fix/...`).

2. **Vincule sua entrega:** Referencie a Issue ou Task correspondente na descrição do Pull Request (ex.: `Closes #2`).

3. **Preencha o Checklist:** Utilize o template padrão do PR para validar a conformidade com os pilares e regras de isolamento antes de solicitar revisão.

4. **Code Review:** Todo Pull Request exige aprovação mínima antes do merge na `main`.

## 📅 Organização das Sprints

O acompanhamento das entregas, histórias de usuário (`US`) e tarefas (`TASK`) é gerenciado diretamente no **GitHub Projects** da organização `days-cloud-studio`.

## 👥 Equipe — Days Cloud Studio

* **Bruna** - Confiabilidade
* **Carlos** - Segurança
* **Gabriele** - Sustentabilidade
* **Kaua** - Otimização de Custo
* **Samuel** - Eficiência de Desempenho
* **Silas Dias** — Arquitetura, Governança Git & Integração - Excelência Operacional