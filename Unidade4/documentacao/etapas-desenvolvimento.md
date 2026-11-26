# Registro das Etapas de Desenvolvimento — SEM DONO

Consolidação das 5 etapas do desenvolvimento do protótipo **SEM DONO**, conforme o cronograma da disciplina **Tendências em Ciência da Computação (UDF — Profa. Kadidja Valéria)**.

**Integrantes:** Heitor de Queiroz Andrade e Pedro Henrique de Oliveira Gomes  
**Aplicação publicada:** https://pixel-perfect-replay-90461.lovable.app  

---

## 01. Definir o Desafio (08/10)
* **Problema:** Dificuldade em organizar tarefas definidas em reuniões e trabalhos em equipe, principalmente quando atividades são citadas sem responsáveis ou prazos claros, gerando esquecimentos e retrabalho.
* **Público-alvo:** Estudantes, grupos acadêmicos e equipes de trabalho.
* **Objetivo e Escopo:** Criar uma aplicação web com IA para analisar atas, anotações e transcrições, listar tarefas com seus respectivos responsáveis, prazos e evidências textuais, e destacar pendências sem inventar informações.
* **Critério de Sucesso:** Identificar corretamente pelo menos **80% das tarefas** em 10 textos de teste, sinalizando ausências com `null` e sem alucinar nomes ou datas.

---

## 02. Escolher e Configurar a Plataforma (15/10)
* **Comparação:** Foram avaliadas as plataformas Bubble, Make e Google AI Studio.
* **Decisão:** Adoção do **Lovable** pela agilidade na criação de aplicações web completas via *vibecoding* (comandos em linguagem natural), integração nativa com backend de IA e facilidade de publicação.
* **Configuração:** Ambiente estruturado com React, TypeScript, TanStack Start, Tailwind CSS, Zod e Lovable AI Gateway no servidor.

---

## 03. Integrar Vibecode / IA (22/10)
* **Desenvolvimento iterativo:** Utilização de prompts estruturados com objetivo, contexto e restrições (documentados em `unidade4/prompts/prompts-vibecoding.md`).
* **Regras de controle:** Instrução explícita para tratar o texto da reunião estritamente como *dado* (defesa contra *prompt injection*), iniciar descrições com verbo no infinitivo, usar `null` quando faltar responsável/prazo e exigir o trecho original como evidência.
* **Integrações e Segurança:** Adição de login Google (Supabase Auth) e backend de leitura de transcrições no Google Drive (`drive.readonly`), mantendo todas as chaves de API e credenciais isoladas no servidor.

---

## 04. Testar e Verificar a Segurança (29/10)
* **Cenários testados:** Textos demonstrativos com tarefas completas e incompletas, campos vazios, entradas abaixo de 10 caracteres ou acima de 8.000 caracteres e controle de taxa (8 análises/minuto por IP).
* **Validações de segurança:** Chamadas à IA executadas apenas no backend, validação de schema JSON com Zod, não persistência dos textos analisados em banco de dados (*Privacy by Design*) e criptografia AES-GCM para chaves de conexão do Drive.
* **Plano de testes:** Bateria de 10 textos (13 tarefas esperadas) registrada em `unidade4/testes/casos-de-teste.md`.

---

## 05. Consolidação Final e Próximos Passos
* **Entregáveis:** Aplicação web publicada, documentação de arquitetura em 4 camadas, gestão de memória, análise ética/LGPD, prompts e casos de teste organizados na pasta `unidade4/`.
* **Limitações atuais:** Aba Google Meet ainda em *"Em breve"* na interface (backend implementado, pendente de conexão visual), limite de 8.000 caracteres por análise e dependência da precisão do modelo em textos muito ambíguos.
* **Próximos passos:** Conectar a aba Google Meet ao backend do Drive, dividir transcrições longas em blocos, registrar a execução completa dos 10 casos de teste e avaliar notificações de acompanhamento.