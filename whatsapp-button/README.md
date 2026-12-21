# WhatsApp Button (`whatsapp-button`)

Botão flutuante de atendimento pelo WhatsApp no canto inferior direito, com animação sutil de atenção e painel expansível no estilo conversa do WhatsApp Web.

> **Referência visual:** implementação padrão usada no `site-valoris`.

---

## Do (Seguir à risca)

### Posicionamento e estrutura
- Container `<aside class="whatsapp-widget">` com `position: fixed` no canto inferior direito:
  - `right: clamp(1rem, 3vw, 2rem)`
  - `bottom: clamp(1rem, 3vw, 2rem)`
  - `z-index: 400`
  - `display: flex; flex-direction: column; align-items: flex-end; gap: 0.75rem;`
  - `pointer-events: none` no container (apenas o botão gatilho e o painel aberto recebem clique).

### Botão gatilho (`.whatsapp-trigger`)
- Formato circular (`border-radius: 9999px`), tamanho `78.4px × 78.4px`.
- Cores oficiais:
  - Fundo: `#25d366`
  - Hover: `#1fbd5b`
  - Ícone SVG oficial do WhatsApp em branco (`#fff`), tamanho `40.6px × 40.6px`.
- Sombra: `0 6px 14px rgba(0, 0, 0, 0.25)`.
- Comportamento e animação:
  - Animação contínua `whatsappGentleJumps 1s 5s infinite` (inicia após `5s`, pulo sutil de `-5px` no eixo Y).
  - No `:hover`: pausa a animação (`animation-play-state: paused`) e eleva `translateY(-2px)`.
  - Quando o painel está aberto (`.is-open`): `animation: none`.

### Painel estilo WhatsApp (`.whatsapp-panel`)
- Largura: `min(360px, calc(100vw - 2rem))`, `border-radius: 16px`.
- Fundo do corpo do chat: `#efeae2`.
- Sombra: `0 14px 30px rgba(0, 0, 0, 0.27)`.
- Transição de abertura/fechamento: `opacity`, `transform: translateY(10px) scale(0.98)` com `transform-origin: bottom right` e `0.3s ease-in-out`.

### Cabeçalho do painel (`.whatsapp-panel-header`)
- Fundo `#008069`, texto `#fff`, altura mínima `68px`, `padding: 0.75rem 0.9rem`.
- Avatar circular (`42px × 42px`, fundo `#fff`, texto `#008069` em negrito).
- Título da marca + subtítulo de status (`rgba(255, 255, 255, 0.86)`).
- Botão de fechar (`×`) circular `36px × 36px` com hover `rgba(0, 0, 0, 0.12)`.

### Corpo do chat e opções (`.whatsapp-chat-body`)
- Altura mínima `300px`, `padding: 1rem 0.85rem 0.9rem`.
- Tag de data centralizada (`.whatsapp-chat-date`): fundo `#d9fdd3`, texto `#54656f`, `border-radius: 6px`.
- Balão de mensagem (`.whatsapp-message`): fundo `#fff`, texto `#111b21`, `border-radius: 0 8px 8px 8px`, rabicho superior esquerdo (`::before`) e horário em `#667781` alinhado à direita.
- Lista de contatos/opções (`.whatsapp-choices`): cards brancos (`#fff`, `border-radius: 8px`, `gap: 0.45rem`) em grid `auto 1fr auto`:
  - Avatar circular `34px × 34px` com fundo `#25d366` e texto `#fff`.
  - Título em negrito (`0.88rem`).
  - Seta `›` em `#008069`.
  - Hover: fundo `#f7fff8` e `transform: translateX(2px)`.

### Acessibilidade e links
- Manter `aria-label`, `aria-expanded`, `aria-controls` no botão e `aria-hidden` no painel sincronizados com o estado.
- Foco visível (`.whatsapp-trigger:focus-visible`, `.whatsapp-panel button:focus-visible`, `.whatsapp-choices a:focus-visible`): `outline: 2px solid #25d366; outline-offset: 3px;`.
- Links externos usando `https://wa.me/<numero>?text=<mensagem_codificada>` com `target="_blank" rel="noreferrer"`.

---

## Ask (Definir antes de implementar)

1. **Contato(s) e número(s):**
   - Será um único atendimento ou múltiplos atendentes/setores?
   - Qual(is) o(s) número(s) no formato internacional sem símbolos (`55` + DDD + número) e o nome/rótulo exibido em cada card?
2. **Mensagem inicial (`?text=`):**
   - Qual texto deve ir pré-preenchido no link do WhatsApp?
   - A mensagem é única para todo o widget ou muda conforme a opção/setor escolhido?
3. **Textos do painel:**
   - Qual nome e inicial/ícone aparecem no cabeçalho?
   - Qual o status exibido abaixo do nome (ex: `online`, `Atendimento comercial`)?
   - Qual a mensagem de boas-vindas dentro do balão branco do chat?
4. **Quando e onde aparece:**
   - Deve aparecer em todas as páginas do site ou apenas em rotas específicas?
   - Deve ficar visível imediatamente ao carregar ou só após algum gatilho (ex: scroll, tempo na página)?
5. **Interação:**
   - O botão deve sempre abrir o painel de conversa ou, se houver apenas 1 contato, pode ir direto para o link?
   - Deve fechar automaticamente ao clicar fora do widget ou pressionar `Escape`?

---

## Referência base (JSX + CSS)

> Substitua os placeholders (`BRAND_NAME`, `BRAND_INITIAL`, `WELCOME_MESSAGE`, `CONTACTS`) pelas respostas da seção **Ask**.

### Estrutura JSX

```jsx
<aside
  className={`whatsapp-widget ${isWhatsappOpen ? "is-open" : ""}`}
  aria-label="Atendimento pelo WhatsApp"
>
  <div id={whatsappPanelId} className="whatsapp-panel" aria-hidden={!isWhatsappOpen}>
    <div className="whatsapp-panel-header">
      <span className="whatsapp-avatar" aria-hidden="true">{BRAND_INITIAL}</span>
      <div>
        <strong>{BRAND_NAME}</strong>
        <span>{STATUS_TEXT}</span>
      </div>
      <button
        type="button"
        onClick={() => setIsWhatsappOpen(false)}
        aria-label="Fechar atendimento"
      >
        ×
      </button>
    </div>

    <div className="whatsapp-chat-body">
      <span className="whatsapp-chat-date">Hoje</span>
      <div className="whatsapp-message">
        <p>{WELCOME_MESSAGE}</p>
        <time>agora</time>
      </div>
      <div className="whatsapp-choices">
        {CONTACTS.map((contact) => (
          <a key={contact.label} href={contact.link} target="_blank" rel="noreferrer">
            <span className="whatsapp-contact-avatar" aria-hidden="true">
              {contact.label.charAt(0)}
            </span>
            <strong>{contact.label}</strong>
            <span className="whatsapp-send-icon" aria-hidden="true">›</span>
          </a>
        ))}
      </div>
    </div>
  </div>

  <button
    className="whatsapp-trigger"
    type="button"
    onClick={() => setIsWhatsappOpen((open) => !open)}
    aria-expanded={isWhatsappOpen}
    aria-controls={whatsappPanelId}
    aria-label={isWhatsappOpen ? "Fechar atendimento pelo WhatsApp" : "Abrir atendimento pelo WhatsApp"}
  >
    <svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M12.04 2a9.84 9.84 0 0 0-8.52 14.76L2 22l5.38-1.41A9.96 9.96 0 0 0 12.04 22 9.84 9.84 0 0 0 12.04 2Zm0 18.34a8.27 8.27 0 0 1-4.22-1.16l-.3-.18-3.2.84.85-3.11-.2-.32a8.17 8.17 0 1 1 7.07 3.93Zm4.53-6.12c-.25-.12-1.47-.72-1.7-.8-.22-.09-.39-.13-.55.12-.16.25-.64.8-.78.97-.14.16-.29.18-.53.06-.25-.12-1.05-.39-2-1.23a7.5 7.5 0 0 1-1.38-1.71c-.14-.25-.01-.38.11-.5.11-.11.25-.29.37-.43.12-.15.16-.25.25-.42.08-.16.04-.31-.02-.43-.06-.13-.56-1.34-.76-1.84-.2-.48-.4-.42-.55-.43h-.47c-.16 0-.43.06-.66.31-.22.25-.86.84-.86 2.05 0 1.2.88 2.37 1 2.54.12.16 1.73 2.64 4.19 3.7.58.25 1.04.4 1.4.52.59.19 1.12.16 1.54.1.47-.07 1.47-.6 1.68-1.18.2-.58.2-1.08.14-1.18-.06-.1-.22-.16-.47-.29Z" />
    </svg>
  </button>
</aside>
```

### CSS

```css
.whatsapp-widget {
  position: fixed;
  right: clamp(1rem, 3vw, 2rem);
  bottom: clamp(1rem, 3vw, 2rem);
  z-index: 400;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.75rem;
  pointer-events: none;
}

.whatsapp-trigger {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 78.4px;
  min-height: 78.4px;
  padding: 0;
  border: 0;
  border-radius: 9999px;
  background: #25d366;
  color: #fff;
  cursor: pointer;
  pointer-events: auto;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.25);
  transition: background 0.2s ease-in-out, transform 0.2s ease-in-out;
  animation: whatsappGentleJumps 1s 5s infinite;
}

.whatsapp-trigger:hover {
  background: #1fbd5b;
  animation-play-state: paused;
  transform: translateY(-2px);
}

.whatsapp-widget.is-open .whatsapp-trigger {
  animation: none;
}

.whatsapp-trigger svg {
  width: 40.6px;
  height: 40.6px;
  fill: currentColor;
}

@keyframes whatsappGentleJumps {
  0%, 38%, 50%, 88%, 100% { transform: translateY(0); }
  19%, 69% { transform: translateY(-5px); }
}

.whatsapp-panel {
  width: min(360px, calc(100vw - 2rem));
  overflow: hidden;
  border-radius: 16px;
  background: #efeae2;
  color: #111b21;
  box-shadow: 0 14px 30px rgba(0, 0, 0, 0.27);
  opacity: 0;
  transform: translateY(10px) scale(0.98);
  transform-origin: bottom right;
  pointer-events: none;
  visibility: hidden;
  transition:
    opacity 0.3s ease-in-out,
    transform 0.3s ease-in-out,
    visibility 0s linear 0.3s;
}

.whatsapp-widget.is-open .whatsapp-panel {
  opacity: 1;
  transform: none;
  pointer-events: auto;
  visibility: visible;
  transition-delay: 0s;
}

.whatsapp-panel-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-height: 68px;
  padding: 0.75rem 0.9rem;
  background: #008069;
  color: #fff;
}

.whatsapp-panel-header div {
  display: flex;
  flex: 1;
  flex-direction: column;
}

.whatsapp-panel-header strong {
  font-size: 0.98rem;
  line-height: 1.3;
}

.whatsapp-panel-header div span {
  color: rgba(255, 255, 255, 0.86);
  font-size: 0.76rem;
}

.whatsapp-avatar,
.whatsapp-contact-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  border-radius: 50%;
  font-weight: 700;
}

.whatsapp-avatar {
  width: 42px;
  height: 42px;
  background: #fff;
  color: #008069;
  font-size: 1.35rem;
}

.whatsapp-panel-header button {
  width: 36px;
  height: 36px;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: #fff;
  font-size: 1.5rem;
  cursor: pointer;
}

.whatsapp-panel-header button:hover {
  background: rgba(0, 0, 0, 0.12);
}

.whatsapp-chat-body {
  min-height: 300px;
  padding: 1rem 0.85rem 0.9rem;
}

.whatsapp-chat-date {
  display: block;
  width: fit-content;
  margin: 0 auto 0.8rem;
  padding: 0.25rem 0.7rem;
  border-radius: 6px;
  background: #d9fdd3;
  color: #54656f;
  font-size: 0.7rem;
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.08);
}

.whatsapp-message {
  position: relative;
  width: min(92%, 300px);
  padding: 0.65rem 0.75rem 0.45rem;
  border-radius: 0 8px 8px 8px;
  background: #fff;
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.1);
}

.whatsapp-message::before {
  content: "";
  position: absolute;
  top: 0;
  left: -8px;
  border-top: 8px solid #fff;
  border-left: 8px solid transparent;
}

.whatsapp-message p {
  margin: 0;
  color: #111b21;
  font-size: 0.88rem;
  line-height: 1.5;
}

.whatsapp-message time {
  display: block;
  margin-top: 0.15rem;
  color: #667781;
  font-size: 0.65rem;
  line-height: 1;
  text-align: right;
}

.whatsapp-choices {
  display: grid;
  gap: 0.45rem;
  margin-top: 0.65rem;
}

.whatsapp-choices a {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: 0.7rem;
  padding: 0.7rem 0.8rem;
  border-radius: 8px;
  background: #fff;
  color: #111b21;
  text-decoration: none;
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.08);
  transition: background 0.2s ease-in-out, transform 0.2s ease-in-out;
}

.whatsapp-choices a:hover {
  background: #f7fff8;
  transform: translateX(2px);
}

.whatsapp-contact-avatar {
  width: 34px;
  height: 34px;
  background: #25d366;
  color: #fff;
  font-size: 0.9rem;
}

.whatsapp-choices strong {
  font-size: 0.88rem;
}

.whatsapp-send-icon {
  color: #008069;
  font-size: 1.5rem;
  line-height: 1;
}

.whatsapp-trigger:focus-visible,
.whatsapp-panel button:focus-visible,
.whatsapp-choices a:focus-visible {
  outline: 2px solid #25d366;
  outline-offset: 3px;
}
```
