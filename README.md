# Projeto Trello

Automação simples no **n8n** que monitora e-mails novos no Gmail e cria cards automaticamente no Trello.

### O que o workflow faz
- Verifica a caixa de entrada do Gmail a cada minuto.
- Procura por e-mails novos não lidos com "projeto" ou "reclamação" no assunto.
- Separa os e-mails em dois caminhos:
  - Assunto contém "projeto" → cria card na lista de Projetos
  - Assunto contém "reclamação" → cria card na lista de Reclamações
- No card do Trello:
  - Título: assunto do e-mail
  - Descrição: trecho do corpo (snippet) + "De: [remetente]"

### Como usar
1. Importe o arquivo `Projeto-trello.json` no seu n8n.
2. Configure as credenciais:
   - Gmail OAuth2 (precisa de permissão para ler e-mails)
   - Trello API
3. Substitua os IDs das listas do Trello:
   - No node "Projetos1": `listId`: coloque o ID da sua lista de projetos
   - No node "Reclamações1": `listId`: coloque o ID da sua lista de reclamações
   (Para pegar o ID: abra o board no Trello → clique na lista → veja a URL ou use node "Get All Lists")
4. Ative o workflow e teste enviando e-mails com "projeto" ou "reclamação" no assunto.

### Observações
- O workflow usa polling a cada minuto (pode mudar para 5-15 min em produção para economizar quota).
- Só processa e-mails não lidos novos (evita duplicatas).
