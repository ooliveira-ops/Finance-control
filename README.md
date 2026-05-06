# Finanças · Controle Pessoal

App de **controle financeiro pessoal** — receitas, despesas, parcelamentos, assinaturas, gráficos e painel admin. Projeto **privado**, de uso pessoal e aprendizado: serve de laboratório para ajustar, melhorar e experimentar.

> Este repositório é apenas a vitrine do projeto: não traz o código-fonte nem instruções para instalar ou reproduzir o app. O acesso ao app é somente por convite.

![React](https://img.shields.io/badge/React-18-blue) ![Vite](https://img.shields.io/badge/Vite-5-purple) ![Tailwind](https://img.shields.io/badge/Tailwind-3-cyan) ![Supabase](https://img.shields.io/badge/Supabase-green) ![Uso](https://img.shields.io/badge/uso-pessoal-orange)

---

## 📑 Sumário

- [📚 Funcionalidades](#-funcionalidades)
- [🧰 Tecnologias](#-tecnologias)
- [⚙️ Como funciona](#️-como-funciona)
- [🎯 Finalidade](#-finalidade)

---

## 📚 Funcionalidades

- **Acesso por convite** — sem cadastro aberto
- **Despesas e receitas** — pendentes e pagas, com categoria, forma de pagamento e filtro por mês
- **Fatura do cartão** e **caixinha** para guardar parte do saldo
- **Parcelamentos** e **assinaturas** acompanhados mês a mês
- **Saldo acumulado**, histórico por mês, gráfico e relatório em PDF
- **Avisos de vencimento** e botão de dúvidas em cada aba
- **Painel admin** para gerenciar usuários e novidades
- **PWA** — instala no celular ou no computador direto do navegador

---

## 🧰 Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | **React** |
| Build | **Vite** |
| Estilo | **Tailwind CSS** |
| Gráficos e relatório | **Recharts** e **jsPDF** |
| Banco, login e permissões | **Supabase** (PostgreSQL e Auth) |
| Testes | **Vitest** e **Playwright** |
| Publicação | **Vercel** e **GitHub Actions** |

---

## ⚙️ Como funciona

O app roda no navegador e conversa diretamente com o banco na nuvem. Cada pessoa vê somente os próprios dados, e as regras de acesso são garantidas pelo banco, não pela tela. Antes de qualquer versão ir ao ar, os testes automatizados rodam.

---

## 🎯 Finalidade

Projeto **pessoal e de uso restrito**, mantido por um único autor para organizar as próprias finanças e para aprender. Não é oferecido como serviço nem como modelo para terceiros, e o código não está disponível para reutilização.
