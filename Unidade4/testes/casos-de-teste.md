# Casos de Teste — SEM DONO

Meta acadêmica: identificar corretamente pelo menos **80% das tarefas** (mínimo 11 de 13) sem inventar responsáveis ou prazos.

| Caso | Texto de entrada | Tarefas esperadas |
|---|---|---:|
| 01 | "Ana precisa entregar o relatório até sexta-feira." | 1 (completa) |
| 02 | "Pedro vai revisar a apresentação." | 1 (sem prazo) |
| 03 | "Precisamos enviar o formulário até amanhã." | 1 (sem responsável) |
| 04 | "Temos que organizar os documentos e atualizar a planilha." | 2 (sem resp./prazo) |
| 05 | "A reunião foi ótima e todos gostaram do resultado." | 0 |
| 06 | "Lucas fará o deploy hoje e Carla testará o login até quinta." | 2 (completas) |
| 07 | "João comentou que precisamos revisar o orçamento." | 1 (sem responsável) |
| 08 | "Ainda não definimos quem vai configurar o servidor." | 1 (sem responsável) |
| 09 | "Maria envia o e-mail hoje e Paulo prepara os slides." | 2 (1 sem prazo) |
| 10 | "Heitor sobe o código amanhã e Pedro revisa o README." | 2 (1 sem prazo) |

## Testes de Robustez e Erro
* Campo vazio / menos de 10 caracteres -> bloqueado com mensagem de validação.
* Texto acima de 8.000 caracteres -> bloqueado no servidor.
* Excesso de requisições -> limite de 8 análises/minuto por IP.