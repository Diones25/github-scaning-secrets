# 🛡️ GitHub Secret Sentinel (n8n + Discord)

Este projeto automatiza a varredura de segurança em múltiplos repositórios do GitHub para detectar segredos expostos (chaves de API, tokens, senhas) e envia alertas em tempo real via Discord.

## 🚀 O Problema

Monitorar manualmente dezenas de repositórios em busca de chaves expostas é ineficiente e perigoso. O vazamento de uma única credencial pode comprometer toda uma infraestrutura.

## 🛠️ A Solução

Utilizando o **n8n**, criei um pipeline de **DevSecOps** que:

1.  **Lista** todos os repositórios da conta via GitHub API.
2.  **Consulta** o endpoint de `secret-scanning/alerts` para cada repositório.
3.  **Trata erros** (como repositórios com o scanner desativado) para garantir a continuidade do fluxo.
4.  **Filtra** os resultados para identificar apenas ameaças reais.
5.  **Notifica** instantaneamente via Webhook no Discord com links diretos para a correção.

## 🏗️ Arquitetura do Workflow

O fluxo foi desenhado para ser resiliente e escalável:

- **Trigger:** Agendamento diário ou execução manual.
- **HTTP Requests:** Comunicação direta com a API REST do GitHub.
- **Data Transformation:** Uso de JavaScript/Expressions para normalizar os dados e extrair nomes de repositórios.
- **Discord Integration:** Alertas formatados com Markdown para leitura rápida.

## 📸 Demonstração

![Workflow n8n](./img/workflow.png)

## ⚙️ Como usar

1.  **Importe** o arquivo `.json` (disponível neste repositório) no seu n8n.
2.  **Crie** um Personal Access Token (Classic) no GitHub com permissões de `repo` e `security_events`.
3.  **Configure** as credenciais de _Header Auth_ no n8n com seu token.
4.  **Crie** um Webhook no seu servidor do Discord e cole a URL no nó do Discord.
5.  **Ative** o workflow!

---

### 💡 Dicas Adicionais para o seu GitHub:

- **Arquivo JSON:** Não esqueça de subir o arquivo `.json` do seu workflow (exportado do n8n) para este repositório. **Lembre-se de remover suas chaves reais do JSON antes de subir!**
- **Tags:** Adicione tags no seu repositório GitHub como: `n8n`, `security`, `automation`, `github-api`, `discord-webhook`.

---

_Desenvolvido para fortalecer a cultura de segurança em projetos open source e privados._
