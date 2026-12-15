# 🎧 Conversor Neural

Aplicação web progressiva (PWA) que converte texto em áudio com síntese de voz, tradução integrada, anotações e avaliação.

> **Projeto de estudo** — desenvolvido durante meus estudos em cibersegurança como solução de acessibilidade para leitura de conteúdo. A versão em produção está disponível no Netlify; este repositório contém uma versão sanitizada do código para fins de portfólio.

## 🎯 Motivação

Durante o curso de cibersegurança, eu tinha dificuldade de ler o conteúdo em alguns momentos. Em vez de só sofrer com isso, construí uma ferramenta que transforma texto em áudio, com tradução e anotações — para estudar ouvindo, no meu ritmo.

## ✨ Funcionalidades

- 🔊 Conversão de texto em áudio (Web Speech API)
- 🌐 Tradução integrada (Google Translate endpoint)
- ⏯️ Controle de velocidade e seleção de voz
- 📝 Anotações com avaliação por estrelas
- 🔍 Busca local com destaque no texto
- 📤 Compartilhamento (WhatsApp, Facebook, Twitter, Telegram, LinkedIn)
- 📲 Instalável como PWA (manifest inline)
- 💾 Persistência local (localStorage)

## 🛠️ Stack

- **HTML5, CSS3 e JavaScript puro** (sem frameworks)
- **Web Speech API** — síntese de voz
- **MediaRecorder + AudioContext** — gravação do áudio gerado
- **PWA** — manifest inline em base64
- **Google Translate endpoint** — tradução
- **Deploy:** Netlify

## 🚀 Demo

🔗 [comfy-duckanoo-d0b9ba.netlify.app](https://comfy-duckanoo-d0b9ba.netlify.app/)

## ⚠️ Aviso

- Projeto de estudo, sem back-end.
- A autenticação é local (localStorage) e **não deve ser usada em produção**.
- A versão deste repositório foi sanitizada: chaves de doação, contatos pessoais e bloqueios de DevTools foram removidos.
- O código original com a versão completa está guardado em backup privado.

## 👤 Autor

**Richarles Vasconcelos (Charlie)**  
🔗 [github.com/Richarles12/portfolio-charlie](https://github.com/Richarles12/portfolio-charlie)
