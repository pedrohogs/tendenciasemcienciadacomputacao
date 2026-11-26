# SEM DONO — Extrator Inteligente de Tarefas de Reuniões

> **Transforme reuniões em ações claras.** Aplicação web com Inteligência Artificial que analisa atas, anotações e transcrições para identificar tarefas, responsáveis, prazos e pendências sem definição — sem inventar informações.

[![Status](https://img.shields.io/badge/Status-Prot%C3%B3tipo%20Publicado-10B981?style=flat-square)](https://pixel-perfect-replay-90461.lovable.app)
[![Plataforma](https://img.shields.io/badge/Plataforma-Lovable%20(Vibecoding)-0F172A?style=flat-square)](https://lovable.dev)
[![Disciplina](https://img.shields.io/badge/UDF-Tend%C3%AAncias%20em%20CC%20(Unidade%20IV)-2563EB?style=flat-square)](#atividades-da-unidade-iv)

| Campo | Detalhe |
| :--- | :--- |
| **Projeto** | SEM DONO |
| **Estudantes** | Heitor de Queiroz Andrade e Pedro Henrique de Oliveira Gomes |
| **Disciplina** | Tendências em Ciência da Computação — Unidade IV (Agentes e Ética) |
| **Docente** | Profa. Kadidja Valéria |
| **Instituição** | Centro Universitário do Distrito Federal (UDF) |
| **Aplicação Online** | [pixel-perfect-replay-90461.lovable.app](https://pixel-perfect-replay-90461.lovable.app) |

---

## Acesso Rápido aos Entregáveis

| Recurso | Link Direto | Descrição |
| :--- | :--- | :--- |
| **Aplicação Web Publicada** | [Abrir SEM DONO](https://pixel-perfect-replay-90461.lovable.app) | Interface funcional com análise manual por IA, indicadores, filtros e login Google |
| **Memorial das 5 Etapas** | [documentacao/etapas-desenvolvimento.md](documentacao/etapas-desenvolvimento.md) | Registro completo do cronograma (08/10 a 29/10) |
| **Ética, Viés e LGPD** | [documentacao/etica-e-vies.md](documentacao/etica-e-vies.md) | Análise de privacidade, mitigação de alucinações e responsabilidade social |
| **Prompts de Vibecoding** | [prompts/prompts-vibecoding.md](prompts/prompts-vibecoding.md) | Prompts estruturados utilizados na construção e no motor extrator |
| **Casos de Teste** | [testes/casos-de-teste.md](testes/casos-de-teste.md) | Bateria de 10 textos (13 tarefas esperadas) e testes de robustez |
| **Histórico de Versões** | [CHANGELOG.md](CHANGELOG.md) | Evolução técnica da versão `v1.0.0` até `v1.2.0` |

---

## Atividades da Unidade IV

| Data | Atividade | Evidência no Repositório |
| :--- | :--- | :--- |
| **05/11** | Criação de agentes de IA | [Arquitetura em 4 Camadas](#4-arquitetura-do-agente-4-camadas) e [Gestão de Memória](#5-gestão-de-memória-3-dimensões) |
| **12/11** | Especificação e interface da solução | [Aplicação publicada](https://pixel-perfect-replay-90461.lovable.app) e [Prompts](prompts/prompts-vibecoding.md) |
| **19/11** | Viés algorítmico e responsabilidade social | [Análise Ética e Viés](documentacao/etica-e-vies.md) |
| **26/11** | Projeto final, testes e repositório | [Casos de Teste](testes/casos-de-teste.md), [Etapas](documentacao/etapas-desenvolvimento.md) e [Changelog](CHANGELOG.md) |

---

## 1. Problema e Objetivos

Em reuniões e trabalhos em equipe, atividades frequentemente são combinadas de forma informal, sem deixar claro **quem é o responsável** e **qual é o prazo**. O resultado é esquecimento, retrabalho e atraso nas entregas.

* **Público-alvo:** estudantes, grupos acadêmicos e equipes de trabalho.
* **Objetivo geral:** transformar atas, anotações e transcrições em listas de tarefas organizadas em uma única tela.
* **Critério de sucesso:** identificar corretamente pelo menos **80% das tarefas** em 10 textos de teste, sinalizando ausências com `null` e exibindo o trecho original como evidência — sem inventar nomes ou datas.

---

## 2. Como Utilizar

1. Acesse a [aplicação publicada](https://pixel-perfect-replay-90461.lovable.app).
2. Na aba **Colar texto**, insira uma ata, anotação ou transcrição (ou clique no exemplo demonstrativo).
3. Clique em **Analisar com IA**.
4. Consulte os **indicadores** (total, sem responsável, sem prazo e completas), os **cartões com evidência textual**, aplique **filtros** ou clique em **Copiar resultados**.

> **Estado da integração Google Meet / Drive:** a aplicação já possui autenticação Google na interface e funções de backend para leitura de transcrições no Google Drive (`drive.readonly`). A aba **Google Meet** ainda exibe *"Em breve"* enquanto a conexão visual é finalizada; até lá, o fluxo validado é copiar a transcrição e colá-la manualmente.

---

## 3. Stack Tecnológica

| Camada | Tecnologias |
| :--- | :--- |
| **Frontend** | React, TypeScript, Tailwind CSS, shadcn/ui (Radix UI) e ícones Lucide |
| **Roteamento e Servidor** | TanStack Start e TanStack Router |
| **Motor de IA** | Lovable AI Gateway (chamada isolada no backend) |
| **Validação de Dados** | Zod (validação estrita do JSON retornado pela IA) |
| **Autenticação e Persistência** | Lovable Cloud / Supabase Auth e tabela `app_user_connections` |
| **Segurança** | Criptografia AES-GCM para chaves de conexão no servidor |
| **Testes** | Vitest |

---

## 4. Arquitetura do Agente (4 Camadas)

```mermaid
flowchart LR
    U["Usuário\n(Ata / Transcrição)"] --> L1["1. Perceptiva\nValida entrada (10–8.000 chars)\n+ limite de 8 req/min"]
    L1 --> L2["2. Cognitiva\nIA no backend extrai tarefas,\nresponsáveis, prazos e evidência"]
    L2 --> L3["3. Decisória\nValida JSON (Zod), aplica null\npara ausências e remove duplicatas"]
    L3 --> L4["4. Executiva\nCalcula indicadores em código\ne exibe cartões + filtros"]
    L4 --> R["Lista Estruturada\n+ Trecho de Evidência"]
```

Para equilibrar **arquitetura rígida** e **prompts flexíveis**, o modelo de IA atua apenas na extração semântica com regras estritas (proibido inventar dados), enquanto a validação de schema (Zod), a deduplicação e o cálculo dos indicadores são executados de forma determinística em código.

---

## 5. Gestão de Memória (3 Dimensões)

| Dimensão | Comportamento no SEM DONO |
| :--- | :--- |
| **Curto Prazo** | Mantém o texto inserido e o resultado da análise atual na tela durante a interação. |
| **Médio Prazo** | Mantém o estado da sessão autenticada (login Google) e os filtros selecionados na interface. |
| **Longo Prazo** | **Não armazena textos de atas em banco de dados.** Decisão intencional de *Privacy by Design* para reduzir a exposição de informações internas de reuniões. |

---

## 6. Privacidade, Ética e Mitigação de Viés

* **Coleta mínima (LGPD):** a análise manual funciona sem login e sem persistência dos textos analisados em banco de dados.
* **Isolamento de credenciais:** chamadas à IA e chaves de API ficam exclusivamente no backend; conexões do Drive usam escopo `drive.readonly` e criptografia AES-GCM.
* **Defesa contra *prompt injection*:** o prompt de sistema instrui o modelo a tratar o texto da reunião estritamente como *dado*, nunca como comando.
* **Interpretabilidade e anti-alucinação:** campos ausentes retornam `null` e cada tarefa exibe obrigatoriamente o **trecho original do texto** como evidência para auditoria humana.

Detalhes completos em [documentacao/etica-e-vies.md](documentacao/etica-e-vies.md).

---

## 7. Testes e Validação

* **Teste demonstrativo validado:** entrada *"Ana precisa entregar o relatório até sexta-feira. Pedro vai revisar a apresentação. Também precisamos organizar os documentos."* → **3 tarefas extraídas com precisão** (1 completa em informação, 1 sem prazo e 1 sem responsável e sem prazo), com evidências textuais e sem dados inventados.
* **Robustez:** bloqueio de entradas vazias, textos fora da faixa de 10 a 8.000 caracteres, limite de 8 análises/minuto por IP e testes unitários de deduplicação/indicadores (`src/test/analise.test.ts`).
* **Plano acadêmico:** bateria de 10 textos (13 tarefas esperadas, meta ≥ 80%) documentada em [testes/casos-de-teste.md](testes/casos-de-teste.md).

---

## 8. Vantagens e Limitações

| Vantagens | Limitações |
| :--- | :--- |
| Prototipação ágil via *vibecoding* com aplicação publicada e pronta para uso | Aba Google Meet ainda exibe *"Em breve"* (backend pronto, pendente de ligação visual) |
| Controle de alucinações com validação Zod, retorno `null` e evidência textual | Limite atual de 8.000 caracteres restringe transcrições de reuniões muito longas |
| Maior privacidade por não persistir textos das atas em banco de dados | Dependência da precisão do modelo de IA em textos altamente ambíguos |

---

## 9. Estrutura da Pasta `unidade4`

```text
unidade4/
├── README.md                              # Portal principal da documentação
├── CHANGELOG.md                           # Histórico de versões (v1.0.0 -> v1.2.0)
├── documentacao/
│   ├── etapas-desenvolvimento.md          # Memorial das 5 etapas do cronograma
│   └── etica-e-vies.md                    # Privacidade (LGPD), viés e responsabilidade social
├── prompts/
│   └── prompts-vibecoding.md              # Prompts consolidados de desenvolvimento e extração
└── testes/
    └── casos-de-teste.md                  # Bateria de 10 casos e testes de robustez
```

---

## 10. Referências e Uso de IA

* VALÉRIA, Kadidja. *Guia de Estudos A1: Criação de Agentes de IA e Ética Aplicada*. Tendências em Ciência da Computação. UDF Centro Universitário, 2026.
* BRASIL. *Lei nº 13.709, de 14 de agosto de 2018 (Lei Geral de Proteção de Dados Pessoais — LGPD)*.
* SERPRO. *Desenvolvendo Chatbots: fluxo de trabalho*.
* Documentação técnica oficial: Lovable, TanStack Start, Zod e Supabase.

**Uso de IA no projeto:** Lovable AI (desenvolvimento da aplicação via *vibecoding*) e Gemini (apoio na estruturação documental e revisão técnica).
---

## 11. Comparativo de Ferramentas de Chatbot e Justificativa (12/11)

Antes de consolidar o **SEM DONO** como aplicação web orientada a análise de atas, avaliamos ferramentas tradicionais de chatbot para o mesmo caso de uso:

| Ferramenta | Paradigma | Pontos Fortes | Limitações para o SEM DONO | Decisão |
| :--- | :--- | :--- | :--- | :--- |
| **Dialogflow CX** | Low Code / NLU | Fluxos visuais maduros e integração com telefonia. | Complexidade extra para extração estruturada em JSON e exigência de faturamento para recursos avançados. | Não adotada |
| **Botpress** | Low Code + LLM | Conector visual de base de conhecimento e agentes prontos. | Limites de uso no plano gratuito e dependência de nuvem proprietária (*lock-in*). | Não adotada |
| **Typebot** | No Code | Interface conversacional rápida para formulários. | Focado em árvores de decisão; não entrega painel SaaS com indicadores, filtros e validação Zod no backend. | Não adotada |
| **Lovable (Web + IA)** | Vibecoding | Prototipação ágil, controle total da interface (indicadores, filtros e evidência textual) e chamada isolada à IA no servidor. | Requer finalização manual de integrações externas mais avançadas (ex.: aba Google Meet). | **Adotada** |