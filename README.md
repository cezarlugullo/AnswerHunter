# AnswerHunter

AnswerHunter is an open-source Chrome extension for studying. It reads the question on the current page, searches the web for evidence, suggests an answer with AI and says how reliable that answer is. Results go to a local binder you can review later with flashcards and spaced repetition.

---

## English

### What it does
- Extracts the question text from the active tab, including pages inside iframes.
- Searches several sources through Serper and ranks the evidence to avoid mixing up similar questions.
- Uses an LLM (Groq by default) to infer the answer when the evidence is weak.
- Labels every answer: `Confirmed by sources`, `Conflict` or `Inconclusive`.
- Saves results to a local binder, with a study hub, flashcards and spaced-repetition review (FSRS).
- Interface in English and Portuguese (Brazil).

### Architecture
- `src/controllers`: popup and binder orchestration
- `src/services`: extraction, search, AI providers, study features
- `src/models`: settings and binder persistence
- `src/views`, `src/popup`, `src/dashboard`, `src/study`: user interface
- `src/i18n`: translations (`en`, `pt-BR`)

### API keys and accounts
- Groq API key (required)
- Serper API key (required)
- Gemini API key (optional fallback)

You enter your own keys in the extension popup (gear icon). Optionally, you can sign in with your own ChatGPT, GitHub Copilot or Google account instead of using an API key; each provider's terms of use apply to that account.

### Local development
1. Clone this repository.
2. Open `chrome://extensions` and enable `Developer mode`.
3. Click `Load unpacked` and select this project folder.
4. Open the extension popup and run the setup.

More detail in [`COMO_INSTALAR.md`](COMO_INSTALAR.md) and [`DOCUMENTATION.md`](DOCUMENTATION.md).

### Privacy and security
- Settings and keys are stored by Chrome in `chrome.storage.sync`; the binder stays in `chrome.storage.local`.
- There is no AnswerHunter server: requests go from your browser straight to the providers you configure.
- Never commit API keys. Early versions of this repository had keys in the source; they have been revoked.

### Native helper (optional)
`src/native` holds prebuilt binaries of an optional helper that the extension talks to through Chrome Native Messaging. Its source code is not in this repository yet.

### License
[MIT](LICENSE) © 2026 Cezar Lugullo. Bundled fonts keep their own licenses.

---

## Português (Brasil)

### O que faz
- Extrai o texto da questão da aba ativa, inclusive de páginas dentro de iframes.
- Busca em várias fontes pelo Serper e ranqueia as evidências para não confundir questões parecidas.
- Usa um modelo de IA (Groq, por padrão) para inferir a resposta quando a evidência é fraca.
- Marca cada resposta como `Confirmado por fontes`, `Conflito` ou `Inconclusivo`.
- Salva os resultados num fichário local, com área de estudo, flashcards e revisão espaçada (FSRS).
- Interface em inglês e português.

### Arquitetura
- `src/controllers`: orquestração do popup e do fichário
- `src/services`: extração, busca, provedores de IA e recursos de estudo
- `src/models`: configurações e persistência do fichário
- `src/views`, `src/popup`, `src/dashboard`, `src/study`: interface
- `src/i18n`: traduções (`en`, `pt-BR`)

### Chaves de API e contas
- Chave da Groq (obrigatória)
- Chave do Serper (obrigatória)
- Chave do Gemini (opcional, reserva)

Você coloca as suas próprias chaves no popup da extensão (ícone de engrenagem). Se preferir, pode entrar com a sua própria conta do ChatGPT, do GitHub Copilot ou do Google em vez de usar uma chave; valem os termos de uso de cada provedor para essa conta.

### Desenvolvimento local
1. Clone este repositório.
2. Abra `chrome://extensions` e ative o `Modo do desenvolvedor`.
3. Clique em `Carregar sem compactação` e selecione a pasta do projeto.
4. Abra o popup da extensão e faça a configuração.

Mais detalhes em [`COMO_INSTALAR.md`](COMO_INSTALAR.md) e [`DOCUMENTATION.md`](DOCUMENTATION.md).

### Privacidade e segurança
- As configurações e as chaves ficam no `chrome.storage.sync` do Chrome; o fichário fica no `chrome.storage.local`.
- Não existe servidor do AnswerHunter: as chamadas saem do seu navegador direto para os provedores que você configurar.
- Nunca faça commit de chaves de API. Versões antigas deste repositório tinham chaves no código; elas foram revogadas.

### Auxiliar nativo (opcional)
A pasta `src/native` traz binários prontos de um auxiliar opcional, com o qual a extensão conversa pelo Native Messaging do Chrome. O código-fonte dele ainda não está neste repositório.

### Licença
[MIT](LICENSE) © 2026 Cezar Lugullo. As fontes incluídas mantêm as próprias licenças.
