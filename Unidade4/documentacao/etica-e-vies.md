# Análise Ética, Viés Algorítmico e Privacidade — SEM DONO

## 1. Privacidade e LGPD (Privacy by Design)
* **Coleta mínima:** análise manual funciona sem login e sem armazenar textos de atas em banco de dados.
* **Proteção de credenciais:** chamadas à IA e chaves de conexão ficam isoladas no backend, com criptografia AES-GCM.
* **Permissões restritas:** integração com Google Drive usa escopo somente leitura (`drive.readonly`).
* **Defesa contra *prompt injection*:** o texto do usuário é tratado estritamente como dado, nunca como comando.

## 2. Viés Algorítmico e Alucinação
* **Viés de linguagem:** reuniões informais, gírias ou frases indiretas podem reduzir a taxa de acerto da extração.
* **Risco de alucinação:** modelos generativos tendem a preencher lacunas inventando datas ou responsáveis.
* **Mitigação aplicada:** retorno obrigatório de `null` para campos ausentes, validação estrita de JSON com Zod e **interpretabilidade** (cada tarefa exibe o trecho exato do texto original para auditoria humana).

## 3. Responsabilidade Social
O sistema atua como **apoio à decisão**, mantendo o ser humano no controle (revisão e validação final das tarefas extraídas).
## 4. Licença Social para Operar (Córdova, 2025)
* **Accountability (Responsabilização):** toda tarefa extraída exibe o trecho original do texto como evidência, permitindo rastrear exatamente o motivo da decisão da IA.
* **Participação:** o escopo e os casos de teste foram desenhados a partir de problemas reais enfrentados por estudantes e equipes em reuniões acadêmicas.
* **Remediação:** o sistema atua como apoio e não como decisão final automática — o usuário revisa, filtra e corrige livremente qualquer pendência ou atribuição antes de copiar ou compartilhar a lista de tarefas.