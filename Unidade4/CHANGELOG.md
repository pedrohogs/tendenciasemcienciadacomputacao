# Changelog — SEM DONO

Registro das principais evoluções do projeto **SEM DONO** ao longo das Unidades 3 e 4 da disciplina Tendências em Ciência da Computação (UDF).

---

## [1.2.0] — 2026-11-26 (Consolidação Unidade IV — Agentes e Ética)

### Adicionado
* Documentação estruturada da Unidade IV (`unidade4/README.md`) com mapeamento da arquitetura em **4 camadas** (Perceptiva, Cognitiva, Decisória e Executiva) e **gestão de memória em 3 dimensões**.
* Documento dedicado de análise ética, viés algorítmico e LGPD (`unidade4/documentacao/etica-e-vies.md`).
* Registro consolidado dos prompts de *vibecoding* (`unidade4/prompts/prompts-vibecoding.md`).
* Plano estruturado com 10 casos de teste e validações de robustez (`unidade4/testes/casos-de-teste.md`).
* Memorial das 5 etapas do cronograma da disciplina (`unidade4/documentacao/etapas-desenvolvimento.md`).

---

## [1.1.0] — 2026-10-31 (Evolução Visual e Integrações Google)

### Adicionado
* Identidade visual em padrão painel SaaS (indicadores de tarefas, filtros por pendência e botão de cópia de resumo).
* Autenticação **Entrar com Google** via Lovable Cloud / Supabase Auth (`11ed2ea8`).
* Funções de backend para conexão OAuth somente leitura (`drive.readonly`) e leitura de transcrições do Google Meet salvas no Google Drive (`a08e2c09`, `8082dac6`), com criptografia AES-GCM das chaves de conexão no servidor.

### Corrigido
* Correção de erro no preview da aplicação publicada (`6e6b8624`).

### Limitação registrada
* A aba **Google Meet** na interface permanece exibindo *"Em breve"* até a ligação visual com o backend do Drive e testes com transcrições reais.

---

## [1.0.0] — 2026-10-29 (Protótipo Inicial Funcional — MVP)

### Adicionado
* Primeira versão funcional publicada no Lovable (`https://pixel-perfect-replay-90461.lovable.app`) com análise de textos de reunião via IA no backend (`b6a35012`).
* Validação estrita de entrada (10 a 8.000 caracteres), limite de 8 análises/minuto por IP, validação de JSON de saída com Zod, remoção de duplicatas e retorno `null` para campos ausentes (evitando alucinações).
* Exibição obrigatória do trecho original como evidência textual para cada tarefa extraída.