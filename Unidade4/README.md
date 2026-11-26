# SEM DONO

> **Transforme reuniões em ações claras.** Aplicação web com inteligência artificial que analisa atas, anotações e transcrições para identificar tarefas, responsáveis, prazos e pendências sem definição.

| | |
|---|---|
| **Estudantes** | Heitor de Queiroz Andrade e Pedro Henrique de Oliveira Gomes |
| **Disciplina** | Tendências em Ciência da Computação — Unidade IV (Agentes e Ética) |
| **Professora** | Kadidja Valéria |
| **Instituição** | UDF Centro Universitário |
| **Plataforma** | Lovable (*vibecoding*) |

**Versão online:** https://pixel-perfect-replay-90461.lovable.app

---

## Atividades da Unidade IV

| Data | Atividade | Onde está |
|---|---|---|
| 05/11 | Criação de agentes de IA | Seções 5 e 6 (Arquitetura em 4 camadas e Memória) |
| 12/11 | Especificação e interface da solução | Seções 1 a 4 e aplicação publicada |
| 19/11 | Viés algorítmico e responsabilidade social | Seções 7 e 8 (Privacidade/LGPD e Viés) |
| 26/11 | Projeto final, testes e repositório | Seções 9 e 10 + `documentacao/ProjetoSemdonoHeitorPedro.pdf` |

---

## 1. Introdução e Problema

Em reuniões e trabalhos em equipe, muitas atividades são mencionadas sem deixar claro **quem é o responsável** e **qual é o prazo**, gerando esquecimentos e retrabalho. O **SEM DONO** resolve isso recebendo textos ou transcrições e extraindo automaticamente uma lista estruturada de tarefas, destacando o que ficou pendente em vez de inventar informações.

**Público-alvo:** estudantes, grupos acadêmicos e equipes de trabalho.

## 2. Objetivos

* **Geral:** transformar anotações e transcrições de reuniões em listas de ações claras em uma única tela.
* **Específicos:**
  * Identificar corretamente pelo menos **80% das tarefas** em textos de teste.
  * Associar responsáveis e prazos apenas quando explícitos no texto (retornando `null` quando ausentes).
  * Exibir o trecho original como evidência de cada tarefa (interpretabilidade).
  * Calcular indicadores (total, sem responsável, sem prazo e completas) e permitir filtros e cópia do resumo.

## 3. Como utilizar

1. Acesse a [aplicação publicada](https://pixel-perfect-replay-90461.lovable.app).
2. Na aba **Colar texto**, insira uma ata, anotação ou transcrição (ou clique no exemplo pronto).
3. Clique em **Analisar com IA**.
4. Visualize os indicadores, os cartões de tarefas com evidência textual e use os filtros ou **Copiar resultados**.

> **Nota sobre Google Meet/Drive:** o backend já possui funções para autenticação Google e leitura de transcrições no Drive, mas a aba **Google Meet** na interface ainda exibe *"Em breve"*. Atualmente, o fluxo validado é copiar a transcrição e colar manualmente.

## 4. Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React, TypeScript, Tailwind CSS, shadcn/ui e Lucide |
| Servidor / Roteamento | TanStack Start e TanStack Router |
| Motor de IA | Lovable AI Gateway (chamada via backend) |
| Validação de saída | Zod (validação estrita de JSON) |
| Autenticação e Banco | Lovable Cloud / Supabase Auth e tabela `app_user_connections` |
| Segurança | Criptografia AES-GCM para chaves de conexão no servidor |
| Testes | Vitest |

## 5. Arquitetura do Agente (4 Camadas)

```mermaid
flowchart TD
    A[Texto ou transcrição inserida pelo usuário] --> P
    P["1. Perceptiva<br/>Recebe o texto, valida tamanho (10 a 8.000 chars) e aplica limite de uso"] --> C
    C["2. Cognitiva<br/>Modelo de IA interpreta intenções, ações, nomes e prazos no backend"] --> D
    D["3. Decisória<br/>Valida JSON com Zod, aplica regras (null se ausente) e remove duplicatas"] --> E
    E["4. Executiva<br/>Calcula indicadores e exibe cartões com evidência textual e filtros"] --> R[Lista de tarefas + evidências]