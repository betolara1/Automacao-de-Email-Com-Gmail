<div align="center">

# ✉️ Automação de E-mail com Gmail

**Script Python que envia um e-mail em HTML para uma lista de contatos usando uma única conexão SMTP autenticada.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail_SMTP-EA4335?style=flat-square&logo=gmail&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Enviar a mesma mensagem, um a um, para dezenas de contatos toma tempo e gera erro. Este script lê os destinatários de um arquivo de texto e dispara um e-mail em HTML para cada um pelo **SMTP do Gmail**, usando só a biblioteca padrão do Python.

Foi um dos meus primeiros scripts de automação, e a mesma ideia virou rotina no trabalho, em integrações e avisos automáticos.

---

## ✨ Funcionalidades

- Lê os destinatários de `email.txt` (um por linha, ignorando linhas vazias).
- **Uma única conexão e login** para todos os envios, com TLS (`starttls`); o Gmail bloqueia menos e o envio fica mais rápido.
- Corpo da mensagem em **HTML**.
- **Erro por destinatário não interrompe o lote**: o script registra a falha e segue.
- Mensagem clara para senha errada e para arquivo ausente.
- Credenciais por **variáveis de ambiente**, nunca no código.

---

## 🏗️ Como funciona

```mermaid
sequenceDiagram
    participant S as main.py
    participant F as email.txt
    participant G as smtp.gmail.com:587
    S->>F: lê os destinatários
    S->>G: STARTTLS + login (senha de app)
    loop cada destinatário
        S->>G: envia a mensagem HTML
        G-->>S: ok ou erro (registra e continua)
    end
    S->>G: fecha a conexão
```

---

## 🛠️ Tecnologias

| | |
|---|---|
| Linguagem | Python 3 |
| Bibliotecas | `smtplib` · `email.message` (biblioteca padrão) |
| Serviço | Gmail SMTP com senha de app |

---

## 🚀 Como executar

1. Ative a verificação em duas etapas na conta Google e gere uma [senha de app](https://myaccount.google.com/apppasswords).
2. Coloque os destinatários em `email.txt`, um por linha.
3. Rode:

```bash
git clone https://github.com/betolara1/Automacao-de-Email-Com-Gmail.git
cd Automacao-de-Email-Com-Gmail
export EMAIL_REMETENTE="voce@gmail.com"
export EMAIL_SENHA_APP="sua-senha-de-app"     # PowerShell: $env:EMAIL_SENHA_APP="..."
python main.py
```

```text
Foram encontrados 2 e-mails para envio.
Email enviado com sucesso para: contato1@empresa.com
Email enviado com sucesso para: cliente2@email.com
```

---

## 🗺️ Próximos passos

- [ ] Assunto e corpo vindos de um template (Jinja2), com o nome do contato
- [ ] Ler os contatos de CSV e gerar um relatório de envios
- [ ] Testes com `unittest.mock` no lugar do SMTP
- [ ] Intervalo entre envios para respeitar os limites do Gmail

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
