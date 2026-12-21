# Gabriel — Barbearia

Barbearia do Gabriel. O cliente reserva horários e o barbeiro gerencia agenda, remarcações e recebimentos.

Consulte o projeto P-FLO-7 no Linear da Florindo Sistemas. Limite as mudanças à pasta gabriel-barbearia/.

1. Ler 02, 07 e a tarefa. Conferir conta, repositório, pasta, versão publicada e PRs abertos.
2. Registrar agente e escopo na tarefa antes de editar. Coordenar alterações sobre os mesmos arquivos.
3. Criar branch por tarefa. Usar ambiente isolado e dados fictícios. Não copiar segredos, cadastros ou e-mails de acesso para o código.
4. Executar os cenários do documento 08. Abrir PR com evidências e plano de reversão. Aguardar aprovação para integrar e publicar.
5. Atualizar Linear, PROGRESS.md e CHANGELOG.md com commit, testes, pendências e próximo passo. Distinguir implementação, publicação e validação pelo cliente.

## Validação

Na pasta do projeto, executar npm test com dependências instaladas e serviços simulados. Testar disputa pelo mesmo horário, limites de 4h e 10min e remarcação sem duplicar sinal ou aviso.
