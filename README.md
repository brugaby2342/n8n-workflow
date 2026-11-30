# NexusHub – Automação Inteligente de Chamados Internos
<p align="center"><img src = "https://img.shields.io/badge/Automação-n8n-brightgreen" /><br/>


## 📋 Sobre o Projeto
Workflow de triagem e atendimento de chamados internos que recebe solicitações por Google Forms e e-mail, classifica cada uma com IA (Groq), roteia por regras e entrega o resultado por Jira, Gmail e Google Sheets, com registro de erros e rastreabilidade.


## Problema e processo escolhido
A NexusHub é uma empresa fictícia de coworking e gestão de espaços corporativos em Santa Catarina, com mais de 180 usuários diários. Ela oferece salas, estações de trabalho e serviços de facilities e de suporte de TI compartilhado.

O processo escolhido é o atendimento a chamados internos (TI, facilities e dúvidas operacionais). Os chamados chegam por formulário e por e-mail, e a triagem era totalmente manual, o que gerava:

- chamados simples (senha de Wi-Fi) misturados com críticos (queda de internet, vazamento);
- atrasos no encaminhamento para TI ou Facilities;
- falta de rastreabilidade e de histórico confiável;
- respostas demoradas a dúvidas que a documentação interna já responde.

A automação assume a triagem e o roteamento inicial, e a intervenção humana fica restrita aos casos que exigem ação direta.

## Arquitetura do workflow

### Workflow principal

**Triggers:** Google Sheets Trigger (nova linha na aba Respostas Forms) e Gmail Trigger (e-mail novo com "Nexus Hub" no assunto, consulta a cada minuto, no máximo 1 e-mail por vez).
**Caminho do Forms:** If (só segue a linha com Processado vazio) → Edit Fields (normaliza nome, e-mail, local, descrição, data e canal) → Update Row (Processado = "Em processamento").
**Caminho do Gmail:** Edit Fields1, com a mesma normalização, direto para a IA. O nome e o e-mail são extraídos do campo From do remetente.
**HTTP Request (Groq):** classifica o chamado e devolve JSON.
**Code:** faz o parse do JSON da IA.
**Switch (4 saídas):** roteia conforme o resultado da IA (tabela abaixo).
**Update Row:** ao fim de qualquer rota, marca Processado = "Sim" na aba Respostas Forms.

| ROTA          | CONDIÇÕES (CAMPOS DA IA)       | AÇÕES       |
| :--- | :--- | :--- |
| **Saída 0 - Procediento simples**      | tipo = Procedimento Simples | Gmail Send (resposta automática) → Sheets Append
| **Saída 1 - Crítico**   | prioridade = Crítica     | Jira Create Issue → Jira Add Comment → Sheets Append
| **Saída 2 - Dados incompletos**  | `dados_completos = false`     | Gmail Send (pedir complemento) → Sheets Append
| **Fallback**    | demais casos       | Jira Create Issue → Jira Add Comment → Sheets Append


### Workflow de erros (separado)
```mermaid
flowchart LR
    A[Error Trigger] --> B["Set<br/>data, workflow, nó,<br/>mensagem de erro, execution_id"]
    B --> C["Google Sheets Append<br/>aba Log de Erros"]
    C --> D["Gmail Send<br/>alerta de erro<br/>assunto: Erro no workflow"]
```

### Decisões de projeto
- Só o Forms passa pelo controle de Processado: apenas o que vem do formulário é registrado na aba Respostas Forms. A marca "Em processamento" é gravada antes da IA, para que um chamado que falhe não seja reprocessado nem gere registros duplicados.
- Workflow de erros não resolutivo: ele só registra e avisa. A correção fica com uma pessoa, o que evita loops.
- Alerta fora do filtro de entrada: o assunto do alerta não contém "Nexus Hub", então o Gmail Trigger não o lê como novo chamado.
- Dados incompletos não são erro: seguem por uma rota própria que pede complemento por e-mail.
- Jira sem campos customizados: o ticket usa só os campos padrão, e o contexto da IA vai no comentário.

P.S.: O detalhamento completo está na Parte Teórica do projeto acadêmico.

## Sistemas integrados

| SISTEMA          | FUNÇÃO DO WORKFLOW       | 
| :--- | :--- | 
| **Google Forms + Google Sheets**      | Entrada dos chamados e abas Respostas Forms, Registro Chamados e Log de Erros  |
| **Gmail**   | Entrada alternativa (filtrada por assunto), resposta automática, pedido de complemento e alerta de erro     | 
| **Groq API (openai/gpt-oss-20b)**   | Classificação, priorização e geração de resposta.   |
| **Jira Cloud**   | Issues e comentários para os times de TI e Facilities   |


## Função da IA
A IA atua como classificador e assistente de suporte. O prompt de sistema traz as regras de classificação e a documentação interna da NexusHub (Wi-Fi, impressora, horários, reserva de salas). A chamada usa temperatura 0,2 e `response_format: json_object`, e a resposta é um JSON com:

| CAMPO          | VALORES       | USO NO FLUXO  |
| :--- | :--- | :--- |
| **tipo**      | Procedimento Simples, TI Hardware, TI Software/Acesso, Facilities, Outro | Habilita a resposta automática em Procedimento Simples.   |
| **prioridade**   | Crítica, Alta, Normal, Baixa     | Crítica leva à rota de escalonamento no Jira.   |
| **dados_completos**   | true ou false   | false leva à rota de pedido de complemento.   |
| **resposta_sugerida**   | texto ao solicitante   | Corpo do e-mail automático.   |
| **resumo, acao_recomendada, time_responsavel, categoria, urgencia_justificativa, palavras_chave**   | texto e lista   | Descrição e comentário do ticket e registro do chamado   |


A IA só classifica e sugere. A única ação sem pessoa é a resposta a dúvidas que a documentação interna já resolve.


## Nós utilizados

- Google Sheets Trigger e Gmail Trigger
- If
- Edit Fields (Set)
- HTTP Request (API da Groq)
- Code (JavaScript – parse do JSON)
- Switch (4 saídas)
- Gmail (Send a message)
- Jira (Create an issue e Add a comment)
- Google Sheets (Append row e Update row)
- Error Trigger (workflow de erros)


## Tratamento de erros e segurança
- Falhas técnicas (API fora do ar, credencial inválida, campo inválido, JSON inválido da IA) fazem a execução falhar e acionam o workflow de erros, que grava no Log de Erros e envia alerta por e-mail.
- Credenciais do Google (OAuth2), Jira (API token) e Groq (API key) ficam no gerenciador de Credentials do n8n, sem aparecer no workflow exportado.
- O prompt da IA contém só informações operacionais, e as respostas automáticas não expõem regras internas de priorização.
- O filtro por assunto do Gmail Trigger faz o workflow ler só e-mails destinados ao processo, e não a caixa de entrada inteira.


## Como executar ou testar

### Pré-requisitos
- Instância do n8n.
- Credenciais configuradas no n8n: Google Sheets e Gmail (OAuth2), Jira Cloud (API token) e Groq (API key).
- Planilha do Google com as abas Respostas Forms (alimentada por um Google Forms), Registro Chamados e Log de Erros.

### Passo a passo
- Importe no n8n o workflow principal e o workflow de erros e associe as credenciais.
- No workflow principal, em Settings → Error workflow, selecione o workflow de erros.
- Ative os dois workflows.
- Ative os nós do Gmail e Google Sheets com suas credenciais.
- Envie um chamado pelo Google Forms ou um e-mail com "NexusHub" no assunto para sua conta gmail conectada.
- Acompanhe a execução no n8n e verifique:
-- o e-mail de resposta (se classificado como Procedimento Simples ou dados incompletos);
-- o ticket criado no Jira (se classificado como Crítico ou Fallback);
-- o registro na aba Registro Chamados;
-- nos chamados do Forms, a coluna Processado passando para "Sim" ou "Em processamento" (se caiu em erro).

### Exemplos de teste

| ROTA         | MENSAGEM DE EXEMPLO      | RESULTADO ESPERADO  |
| :--- | :--- | :--- |
| **tipo**      | Procedimento Simples, TI Hardware, TI Software/Acesso, Facilities, Outro | Habilita a resposta automática em Procedimento Simples.   |
| **prioridade**   | Crítica, Alta, Normal, Baixa     | Crítica leva à rota de escalonamento no Jira.   |
| **dados_completos**   | true ou false   | false leva à rota de pedido de complemento.   |
| **resposta_sugerida**   | texto ao solicitante   | Corpo do e-mail automático.   |
| **resumo, acao_recomendada, time_responsavel, categoria, urgencia_justificativa, palavras_chave**   | texto e lista   | Descrição e comentário do ticket e registro do chamado   |


Rota
Mensagem de exemplo
Resultado esperado
Procedimento Simples
"Como conectar no Wi-Fi da empresa?"
Resposta automática por e-mail
Crítico
"Não tem internet em nenhuma sala do andar"
Issue e comentário no Jira
Dados incompletos
"Não está funcionando"
E-mail pedindo complemento
Fallback
"O mouse da minha mesa parou de funcionar"
Issue e comentário no Jira


Para testar o tratamento de erros, force uma falha (por exemplo, um endereço de e-mail inválido no nó de envio) e confira a linha no Log de Erros e o e-mail de alerta.


Evidências
Incluir aqui os prints da execução:

workflow principal e workflow de erros no n8n;
execução bem-sucedida de cada rota do Switch;
tickets criados no Jira;
e-mails enviados (resposta automática e pedido de complemento);
abas Registro Chamados e Log de Erros preenchidas;
e-mail de alerta de erro.

Projeto da disciplina Automação de Processos e Workflows – AI Workflow: Construindo uma Automação Inteligente de Ponta a Ponta com n8n.

Desenvolvido para a disciplina de Automação de Processos e Workflows.
