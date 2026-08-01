# Handleiding: ARC AI Chatbot Implementeren op een Andere Website

Deze handleiding bevat alle benodigde HTML, CSS en JavaScript om de ARC AI Assistent-chatbot (rechtsonder in de hoek) over te zetten naar een andere website. De chatbot communiceert met een n8n webhook en ondersteunt verschillende onderwerpen (categorieën) met specifieke prompt-prefixes.

---

## Inhoudsopgave
1. [Overzicht van de Chatbot](#overzicht-van-de-chatbot)
2. [Stap 1: HTML Markup](#stap-1-html-markup)
3. [Stap 2: CSS Styles (Luxe Glasmorfisme Design)](#stap-2-css-styles-luxe-glasmorfisme-design)
4. [Stap 3: JavaScript Functionaliteit](#stap-3-javascript-functionaliteit)
5. [Stap 4: Aanpassen voor de Nieuwe Website](#stap-4-aanpassen-voor-de-nieuwe-website)
   - [Webhook URL's wijzigen](#1-webhook-urls-wijzigen)
   - [Onderwerpen (Categorieën) aanpassen](#2-onderwerpen-categorieën-aanpassen)
   - [Payload (Context & Statistieken) opschonen/aanpassen](#3-payload-context--statistieken-opschonen-en-aanpassen)

---

## Overzicht van de Chatbot

De chatbot bestaat uit:
1. **Een Launcher-knop** (zwevend rechtsonder met een pulse-animatie).
2. **Een Chat-venster** (met een glasmorfisme-achtergrond, scrollbare berichten, en een invoerveld).
3. **Onderwerpseffecten**: Gebruikers moeten eerst een onderwerp kiezen voordat ze kunnen chatten. Dit helpt de AI om de juiste context te begrijpen.
4. **n8n Webhook-koppeling**: Berichten worden verstuurd naar een n8n webhook. Er wordt automatisch gedetecteerd of de site op `localhost` draait (om de test-webhook te gebruiken) of in productie (voor de live-webhook).

---

## Stap 1: HTML Markup

Plaats deze HTML-code vlak voor de sluitende `</body>`-tag van de nieuwe website.

```html
<!-- AI Assistant Widget -->
<button class="ai-chat-launcher" id="ai-chat-launcher" aria-label="Open AI Assistent">
  <svg viewBox="0 0 24 24">
    <path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm0 14H6l-2 2V4h16v12z"/>
    <circle cx="9" cy="9" r="1.5"/>
    <circle cx="15" cy="9" r="1.5"/>
    <path d="M8 12.5c1.5 1.5 4.5 1.5 6 0" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" fill="none"/>
  </svg>
</button>

<div class="ai-chat-window" id="ai-chat-window">
  <div class="ai-chat-header">
    <div class="ai-chat-header-info">
      <div class="ai-chat-avatar">🤖</div>
      <div class="ai-chat-title-container">
        <span class="ai-chat-title">AI Assistent</span>
        <span class="ai-chat-status"><span class="ai-chat-status-dot"></span>Online</span>
      </div>
    </div>
    <button class="ai-chat-close" aria-label="Sluit chat">&times;</button>
  </div>
  
  <div class="ai-chat-messages" id="ai-chat-messages">
    <!-- Eerste welkomstbericht en categorieën worden hier dynamisch ingevoegd via JS -->
  </div>
  
  <div class="ai-chat-input-area disabled" id="ai-chat-input-area">
    <button class="ai-chat-active-category" id="ai-chat-category-badge" onclick="window.changeCategory()" style="display:none" title="Klik om van onderwerp te wisselen"></button>
    <form class="ai-chat-input-form" id="ai-chat-input-form">
      <input type="text" class="ai-chat-input" id="ai-chat-input" placeholder="Kies eerst een onderwerp..." autocomplete="off" required>
      <button type="submit" class="ai-chat-send" aria-label="Verstuur bericht">
        <svg viewBox="0 0 24 24">
          <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
        </svg>
      </button>
    </form>
  </div>
</div>
```

---

## Stap 2: CSS Styles (Luxe Glasmorfisme Design)

Voeg deze CSS-regels toe aan het stylesheet van de nieuwe website (bijvoorbeeld in een `<style>` tag in de `<head>` of in een apart `.css` bestand).

```css
/* AI Assistant CSS — Luxe Edition */
.ai-chat-launcher {
  position: fixed;
  bottom: 28px;
  right: 28px;
  width: 62px;
  height: 62px;
  border-radius: 50%;
  background: linear-gradient(135deg, #7c3aed, #6366f1, #4f46e5);
  color: white;
  border: none;
  box-shadow: 0 6px 24px rgba(99, 102, 241, 0.4), 0 0 0 0 rgba(124, 58, 237, 0);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.ai-chat-launcher:hover {
  transform: scale(1.1) translateY(-2px);
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.55), 0 0 0 4px rgba(124, 58, 237, 0.15);
}

.ai-chat-launcher:active {
  transform: scale(0.94);
}

.ai-chat-launcher svg {
  width: 28px;
  height: 28px;
  fill: currentColor;
  filter: drop-shadow(0 1px 2px rgba(0,0,0,0.15));
}

.ai-chat-launcher::before {
  content: '';
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: inherit;
  opacity: 0.3;
  z-index: -1;
  animation: launcher-pulse 2.5s infinite;
}

.ai-chat-launcher::after {
  content: '';
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: inherit;
  opacity: 0.15;
  z-index: -1;
  animation: launcher-pulse 2.5s 0.5s infinite;
}

@keyframes launcher-pulse {
  0% {
    transform: scale(1);
    opacity: 0.35;
  }
  70% {
    transform: scale(1.6);
    opacity: 0;
  }
  100% {
    transform: scale(1.6);
    opacity: 0;
  }
}

.ai-chat-window {
  position: fixed;
  bottom: 106px;
  right: 28px;
  width: 440px;
  height: 640px;
  max-width: calc(100vw - 48px);
  max-height: calc(100vh - 120px);
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(24px) saturate(1.6);
  -webkit-backdrop-filter: blur(24px) saturate(1.6);
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 20px;
  box-shadow:
    0 24px 80px rgba(0, 0, 0, 0.12),
    0 8px 24px rgba(99, 102, 241, 0.06),
    inset 0 1px 0 rgba(255, 255, 255, 0.6);
  display: flex;
  flex-direction: column;
  z-index: 10000;
  opacity: 0;
  transform: translateY(24px) scale(0.92);
  pointer-events: none;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  overflow: hidden;
}

.ai-chat-window.show {
  opacity: 1;
  transform: translateY(0) scale(1);
  pointer-events: auto;
}

.ai-chat-header {
  background: linear-gradient(135deg, #1a1a2e 0%, #2d1b69 100%);
  color: white;
  padding: 20px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  position: relative;
  overflow: hidden;
}

.ai-chat-header::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.15), transparent 70%);
  pointer-events: none;
}

.ai-chat-header-info {
  display: flex;
  align-items: center;
  gap: 14px;
}

.ai-chat-avatar {
  width: 42px;
  height: 42px;
  background: rgba(255, 255, 255, 0.12);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  box-shadow: 0 0 0 2px rgba(99, 102, 241, 0.3), 0 0 16px rgba(99, 102, 241, 0.15);
  transition: box-shadow 0.3s;
}

.ai-chat-title-container {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.ai-chat-title {
  font-weight: 700;
  font-size: 16px;
  letter-spacing: -0.2px;
}

.ai-chat-status {
  font-size: 11px;
  opacity: 0.8;
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 500;
}

.ai-chat-status-dot {
  width: 8px;
  height: 8px;
  background-color: #10b981;
  border-radius: 50%;
  display: inline-block;
  box-shadow: 0 0 12px #10b981, 0 0 4px #10b981;
  animation: status-glow 2s infinite ease-in-out;
}

@keyframes status-glow {
  0%, 100% { box-shadow: 0 0 8px #10b981, 0 0 4px #10b981; }
  50% { box-shadow: 0 0 16px #10b981, 0 0 8px #10b981; }
}

.ai-chat-close {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: white;
  opacity: 0.7;
  font-size: 18px;
  cursor: pointer;
  width: 32px;
  height: 32px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.ai-chat-close:hover {
  opacity: 1;
  background: rgba(255, 255, 255, 0.15);
  transform: scale(1.05);
}

.ai-chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  scroll-behavior: smooth;
}

.ai-chat-messages::-webkit-scrollbar {
  width: 5px;
}

.ai-chat-messages::-webkit-scrollbar-track {
  background: transparent;
}

.ai-chat-messages::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.12);
  border-radius: 10px;
}

.ai-chat-messages::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 0, 0, 0.2);
}

.ai-chat-bubble {
  max-width: 82%;
  padding: 14px 18px;
  border-radius: 16px;
  font-size: 14px;
  line-height: 1.5;
  word-break: break-word;
  animation: bubble-appear 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  transition: transform 0.15s;
}

.ai-chat-bubble:hover {
  transform: translateY(-1px);
}

@keyframes bubble-appear {
  from {
    opacity: 0;
    transform: translateY(12px) scale(0.96);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.ai-chat-bubble.assistant {
  align-self: flex-start;
  background: rgba(240, 240, 248, 0.85);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  color: #1a1a1a;
  border-bottom-left-radius: 4px;
  border: 1px solid rgba(0, 0, 0, 0.04);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.ai-chat-bubble.user {
  align-self: flex-end;
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 50%, #4f46e5 100%);
  color: white;
  border-bottom-right-radius: 4px;
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.25), 0 1px 4px rgba(99, 102, 241, 0.1);
}

.ai-chat-bubble.error {
  align-self: flex-start;
  background: rgba(255, 234, 234, 0.9);
  backdrop-filter: blur(8px);
  color: #b30000;
  border: 1px solid #f5b3b3;
  border-bottom-left-radius: 4px;
}

.ai-chat-bubble strong {
  font-weight: 600;
}

.ai-chat-bubble code {
  font-family: 'SF Mono', 'Fira Code', monospace;
  background: rgba(0, 0, 0, 0.06);
  padding: 2px 6px;
  border-radius: 5px;
  font-size: 12px;
}

.ai-chat-bubble.user code {
  background: rgba(255, 255, 255, 0.2);
}

.ai-chat-bubble ul, .ai-chat-bubble ol {
  margin-left: 18px;
  margin-top: 8px;
  margin-bottom: 8px;
}

.ai-chat-bubble li {
  margin-bottom: 5px;
}

.ai-chat-typing {
  align-self: flex-start;
  background: rgba(240, 240, 248, 0.85);
  backdrop-filter: blur(8px);
  padding: 14px 20px;
  border-radius: 16px;
  border-bottom-left-radius: 4px;
  border: 1px solid rgba(0, 0, 0, 0.04);
  display: flex;
  gap: 5px;
  align-items: center;
  width: 60px;
  justify-content: center;
}

.ai-chat-typing-dot {
  width: 8px;
  height: 8px;
  background: linear-gradient(135deg, #6366f1, #4f46e5);
  border-radius: 50%;
  animation: typing-wave 1.4s infinite ease-in-out both;
}

.ai-chat-typing-dot:nth-child(1) { animation-delay: -0.32s; }
.ai-chat-typing-dot:nth-child(2) { animation-delay: -0.16s; }

@keyframes typing-wave {
  0%, 80%, 100% {
    transform: scale(0.4);
    opacity: 0.4;
  }
  40% {
    transform: scale(1);
    opacity: 1;
  }
}

.ai-chat-input-area {
  padding: 16px 20px;
  background: linear-gradient(to top, rgba(249, 249, 255, 1), rgba(255, 255, 255, 0.95));
  border-top: 1px solid rgba(0, 0, 0, 0.06);
  display: flex;
  gap: 10px;
  align-items: center;
}

.ai-chat-input-form {
  display: flex;
  width: 100%;
  gap: 10px;
  align-items: center;
}

.ai-chat-input {
  flex: 1;
  border: 1.5px solid #e0e0e8;
  border-radius: 24px;
  padding: 12px 20px;
  font-size: 14px;
  outline: none;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  background: rgba(255, 255, 255, 0.9);
  font-family: inherit;
}

.ai-chat-input::placeholder {
  color: #a0a0b0;
}

.ai-chat-input:focus {
  border-color: #6366f1;
  background: white;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.12), 0 2px 8px rgba(99, 102, 241, 0.08);
}

.ai-chat-send {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: linear-gradient(135deg, #7c3aed, #6366f1);
  color: white;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  flex-shrink: 0;
  box-shadow: 0 2px 8px rgba(99, 102, 241, 0.25);
}

.ai-chat-send:hover {
  background: linear-gradient(135deg, #6d28d9, #4f46e5);
  transform: scale(1.08);
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.35);
}

.ai-chat-send:active {
  transform: scale(0.92);
}

.ai-chat-send svg {
  width: 16px;
  height: 16px;
  fill: currentColor;
  filter: drop-shadow(0 1px 1px rgba(0,0,0,0.15));
}

/* Category Selector */
.ai-chat-category-selector {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 4px;
}

.ai-chat-category-label {
  font-size: 12px;
  font-weight: 600;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 2px;
}

.ai-chat-category-btn {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border-radius: 12px;
  border: 1.5px solid rgba(0, 0, 0, 0.06);
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(8px);
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  text-align: left;
  font-family: inherit;
  color: #1a1a1a;
}

.ai-chat-category-btn:hover {
  border-color: rgba(99, 102, 241, 0.3);
  background: rgba(99, 102, 241, 0.06);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.08);
}

.ai-chat-category-btn:active {
  transform: scale(0.98);
}

.ai-chat-category-icon {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  flex-shrink: 0;
}

.ai-chat-category-icon.planning {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.15), rgba(124, 58, 237, 0.1));
}

.ai-chat-category-icon.kennis {
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.15), rgba(5, 150, 105, 0.1));
}

.ai-chat-category-icon.systeem {
  background: linear-gradient(135deg, rgba(245, 158, 11, 0.15), rgba(217, 119, 6, 0.1));
}

.ai-chat-category-text {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.ai-chat-category-title {
  font-size: 14px;
  font-weight: 600;
  color: #1a1a1a;
}

.ai-chat-category-desc {
  font-size: 11px;
  color: #888;
  line-height: 1.3;
}

/* Active Category Badge in Input Area */
.ai-chat-active-category {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px 5px 10px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
  flex-shrink: 0;
  border: none;
  font-family: inherit;
}

.ai-chat-active-category:hover {
  filter: brightness(0.95);
  transform: scale(1.02);
}

.ai-chat-active-category.planning {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.12), rgba(124, 58, 237, 0.08));
  color: #6366f1;
}

.ai-chat-active-category.kennis {
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.12), rgba(5, 150, 105, 0.08));
  color: #059669;
}

.ai-chat-active-category.systeem {
  background: linear-gradient(135deg, rgba(245, 158, 11, 0.12), rgba(217, 119, 6, 0.08));
  color: #d97706;
}

.ai-chat-active-category .cat-emoji {
  font-size: 13px;
}

.ai-chat-active-category .cat-change {
  font-size: 9px;
  opacity: 0.6;
  margin-left: 2px;
}

/* Input disabled state */
.ai-chat-input-area.disabled {
  opacity: 0.5;
  pointer-events: none;
}

.ai-chat-input-area .ai-chat-input-wrapper {
  display: flex;
  width: 100%;
  gap: 10px;
  align-items: center;
}

@media (max-width: 480px) {
  .ai-chat-window {
    bottom: 0;
    right: 0;
    width: 100vw;
    height: 100vh;
    max-width: 100vw;
    max-height: 100vh;
    border-radius: 0;
    border: none;
  }
}
```

---

## Stap 3: JavaScript Functionaliteit

Plaats deze JavaScript-code in een `<script>` tag onderaan de pagina, of in een extern `.js` bestand dat wordt geladen. 

> [!NOTE]
> De code bevat HTML-escaping en markdown-naar-HTML formatting (voor vetgedrukte tekst, cursieve tekst, inline code en opsommingstekens).

```javascript
(function() {
  let chatInitialized = false;
  let selectedCategory = null;

  // 1. Configuratie van de onderwerpen
  const CHAT_CATEGORIES = {
    planning: {
      label: 'Planning',
      emoji: '📋',
      desc: 'Status, voortgang en planning van features',
      cssClass: 'planning',
      promptPrefix: '[CONTEXT: Deze vraag gaat over de PLANNING — de status, voortgang, prioriteit en tijdsinschatting van features en modules in het dashboard. Gebruik de dashboardData om concrete antwoorden te geven over welke features live zijn, in ontwikkeling, of nog gebouwd moeten worden.]'
    },
    kennis: {
      label: 'Algemene kennis',
      emoji: '📖',
      desc: 'Uitleg over functies, modules en instellingen',
      cssClass: 'kennis',
      promptPrefix: '[CONTEXT: Deze vraag gaat over ALGEMENE KENNIS — de gebruiker wil uitleg over wat een bepaalde functie, module of instelling doet, hoe iets werkt, of wat het verschil is tussen bepaalde onderdelen van het ARC Booking systeem. Gebruik de kennisbank om een helder, informatief antwoord te geven.]'
    },
    systeem: {
      label: 'Systeem',
      emoji: '⚙️',
      desc: 'Technische vragen, bugs en configuratie',
      cssClass: 'systeem',
      promptPrefix: '[CONTEXT: Deze vraag gaat over het SYSTEEM — technische werking, configuratie, bugs, integraties, API\'s of foutmeldingen. Geef een technisch nauwkeurig antwoord en verwijs waar nodig naar de juiste instellingenpagina of documentatie.]'
    }
  };

  // Genereer een unieke sessie-ID voor de chat
  function getChatSessionId() {
    try {
      let sessId = sessionStorage.getItem('ai-chat-session-id');
      if (!sessId) {
        sessId = 'arc-chat-' + Math.random().toString(36).substring(2, 15) + '-' + Date.now();
        sessionStorage.setItem('ai-chat-session-id', sessId);
      }
      return sessId;
    } catch (e) {
      return 'arc-chat-fallback-' + Date.now() + '-' + Math.random().toString(36).substring(2, 10);
    }
  }

  // HTML escape hulpfunctie om XSS te voorkomen
  function escapeHtml(text) {
    const map = {
      '&': '&amp;',
      '<': '&lt;',
      '>': '&gt;',
      '"': '&quot;',
      "'": '&#039;'
    };
    return text.replace(/[&<>"']/g, function(m) { return map[m]; });
  }

  // Eenvoudige markdown-naar-HTML formatter voor antwoorden van de AI
  function formatMessageText(text) {
    let html = escapeHtml(text);
    
    // Bold: **text**
    html = html.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
    
    // Italic: *text*
    html = html.replace(/\*(.*?)\*/g, '<em>$1</em>');
    
    // Inline code: `code`
    html = html.replace(/`(.*?)`/g, '<code>$1</code>');
    
    // Lists: Regels die beginnen met "- " of "* "
    const lines = html.split('\n');
    let inList = false;
    let formattedLines = [];
    
    lines.forEach(line => {
      const trimmed = line.trim();
      if (trimmed.startsWith('- ') || trimmed.startsWith('* ')) {
        if (!inList) {
          formattedLines.push('<ul>');
          inList = true;
        }
        formattedLines.push(`<li>${trimmed.substring(2)}</li>`);
      } else {
        if (inList) {
          formattedLines.push('</ul>');
          inList = false;
        }
        formattedLines.push(line);
      }
    });
    
    if (inList) {
      formattedLines.push('</ul>');
    }
    
    return formattedLines.join('<br>').replace(/<\/ul><br>/g, '</ul>').replace(/<br><ul>/g, '<ul>');
  }

  // Open of sluit het chatvenster
  window.toggleAiChat = function() {
    const chatWindow = document.getElementById('ai-chat-window');
    chatWindow.classList.toggle('show');
    
    if (chatWindow.classList.contains('show')) {
      if (!chatInitialized) {
        initializeChat();
      } else if (selectedCategory) {
        document.getElementById('ai-chat-input').focus();
      }
    }
  };

  // Voeg een tekstballon toe aan het gesprek
  function appendChatBubble(text, sender) {
    const container = document.getElementById('ai-chat-messages');
    const bubble = document.createElement('div');
    bubble.className = `ai-chat-bubble ${sender}`;
    
    if (sender === 'assistant') {
      bubble.innerHTML = formatMessageText(text);
    } else if (sender === 'error') {
      bubble.innerHTML = `⚠️ <strong>Fout:</strong> ${escapeHtml(text)}`;
    } else {
      bubble.textContent = text;
    }
    
    container.appendChild(bubble);
    container.scrollTop = container.scrollHeight;
  }

  // Voeg de onderwerpen-knoppen toe aan het chatverloop
  function appendCategorySelector() {
    const container = document.getElementById('ai-chat-messages');
    const selectorDiv = document.createElement('div');
    selectorDiv.className = 'ai-chat-category-selector';
    selectorDiv.id = 'ai-chat-category-selector';
    selectorDiv.innerHTML = `
      <span class="ai-chat-category-label">Kies een onderwerp</span>
      ${Object.entries(CHAT_CATEGORIES).map(([key, cat]) => `
        <button class="ai-chat-category-btn" data-category="${key}">
          <span class="ai-chat-category-icon ${cat.cssClass}">${cat.emoji}</span>
          <span class="ai-chat-category-text">
            <span class="ai-chat-category-title">${cat.label}</span>
            <span class="ai-chat-category-desc">${cat.desc}</span>
          </span>
        </button>
      `).join('')}
    `;
    container.appendChild(selectorDiv);
    container.scrollTop = container.scrollHeight;

    // Voeg klik handlers toe aan de knoppen
    selectorDiv.querySelectorAll('.ai-chat-category-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        selectCategory(btn.dataset.category);
      });
    });
  }

  // Activeer een geselecteerd onderwerp
  function selectCategory(categoryKey) {
    const cat = CHAT_CATEGORIES[categoryKey];
    if (!cat) return;

    selectedCategory = categoryKey;

    // Verwijder de selector uit de chatgeschiedenis
    const selector = document.getElementById('ai-chat-category-selector');
    if (selector) selector.remove();

    // Toon de keuze van de gebruiker als een chatballon
    appendChatBubble(`${cat.emoji} ${cat.label}`, 'user');

    // Welkomstberichten per categorie
    const responses = {
      planning: 'Je wilt iets weten over de planning. Stel je vraag — ik kan je vertellen over de status, voortgang en tijdsinschatting van features.',
      kennis: 'Je wilt meer weten over het systeem. Stel je vraag — ik leg graag uit hoe functies, modules en instellingen werken.',
      systeem: 'Je hebt een technische vraag. Stel je vraag — ik help je met configuratie, integraties en foutmeldingen.'
    };
    appendChatBubble(responses[categoryKey], 'assistant');

    // Activeer het invoerveld en toon de badge van het actieve onderwerp
    const inputArea = document.getElementById('ai-chat-input-area');
    inputArea.classList.remove('disabled');

    updateCategoryBadge(categoryKey);

    // Update de placeholder van het invoerveld
    const input = document.getElementById('ai-chat-input');
    const placeholders = {
      planning: 'Vraag over de planning...',
      kennis: 'Vraag over een functie of module...',
      systeem: 'Beschrijf je technische vraag...'
    };
    input.placeholder = placeholders[categoryKey];
    input.focus();
  }

  // Toon welk onderwerp momenteel actief is boven het invoerveld
  function updateCategoryBadge(categoryKey) {
    const cat = CHAT_CATEGORIES[categoryKey];
    const badge = document.getElementById('ai-chat-category-badge');
    if (!badge) return;

    badge.className = `ai-chat-active-category ${cat.cssClass}`;
    badge.innerHTML = `<span class="cat-emoji">${cat.emoji}</span>${cat.label}<span class="cat-change">✎</span>`;
    badge.style.display = 'flex';
  }

  // Schakel terug naar de onderwerpen-keuze (wisselen van onderwerp)
  window.changeCategory = function() {
    selectedCategory = null;

    // Verberg onderwerpbadge
    const badge = document.getElementById('ai-chat-category-badge');
    if (badge) badge.style.display = 'none';

    // Deactiveer invoerveld
    const inputArea = document.getElementById('ai-chat-input-area');
    inputArea.classList.add('disabled');

    // Reset placeholder
    document.getElementById('ai-chat-input').placeholder = 'Kies eerst een onderwerp...';

    // Toon keuzemenu opnieuw
    appendChatBubble('Geen probleem! Kies een ander onderwerp:', 'assistant');
    appendCategorySelector();
  };

  // Toon de typ-indicator
  function showTypingIndicator() {
    const container = document.getElementById('ai-chat-messages');
    const indicator = document.createElement('div');
    indicator.className = 'ai-chat-typing';
    indicator.id = 'ai-chat-typing-indicator';
    indicator.innerHTML = `
      <span class="ai-chat-typing-dot"></span>
      <span class="ai-chat-typing-dot"></span>
      <span class="ai-chat-typing-dot"></span>
    `;
    container.appendChild(indicator);
    container.scrollTop = container.scrollHeight;
  }

  // Verberg de typ-indicator
  function removeTypingIndicator() {
    const indicator = document.getElementById('ai-chat-typing-indicator');
    if (indicator) {
      indicator.remove();
    }
  }

  // Initialiseer de chat bij het eerste keer openen
  function initializeChat() {
    chatInitialized = true;
    appendChatBubble("Hoi! Ik ben de AI Assistent. Waar kan ik je mee helpen? Kies hieronder een onderwerp om te beginnen.", "assistant");
    appendCategorySelector();

    // Start met invoerveld uitgeschakeld
    const inputArea = document.getElementById('ai-chat-input-area');
    inputArea.classList.add('disabled');
  }

  // Verstuur het bericht naar de webhook
  window.sendAiMessage = async function(event) {
    if (event) event.preventDefault();
    
    const input = document.getElementById('ai-chat-input');
    const text = input.value.trim();
    if (!text) return;
    
    // Wis invoerveld
    input.value = '';
    
    // Voeg gebruikersbericht toe
    appendChatBubble(text, 'user');
    
    // Toon typ-indicator
    showTypingIndicator();
    
    try {
      // Bepaal de contextuele prompt-prefix op basis van het gekozen onderwerp
      const cat = selectedCategory ? CHAT_CATEGORIES[selectedCategory] : null;
      const augmentedMessage = cat ? `${cat.promptPrefix}\n\nVraag: ${text}` : text;

      // Bouw de payload op
      const payload = {
        message: augmentedMessage,
        chatInput: augmentedMessage,
        question: text,
        category: selectedCategory || 'onbekend',
        categoryLabel: cat ? cat.label : 'Geen categorie',
        sessionId: getChatSessionId(),
        // OPMERKING: 'stats' en 'dashboardData' zijn weggelaten of aangepast voor de nieuwe website (zie Stap 4)
      };
      
      // Live webhook URL van n8n
      let webhookUrl = 'https://ceesodd.app.n8n.cloud/webhook/e14414f0-2dcb-4261-9b72-921060aeca94';
      
      // Automatische omleiding naar test-webhook op localhost of met ?test/?env query params
      const urlParams = new URLSearchParams(window.location.search);
      if (window.location.hostname === 'localhost' || 
          window.location.hostname === '127.0.0.1' || 
          window.location.protocol === 'file:' || 
          urlParams.has('test') || 
          urlParams.has('env')) {
        webhookUrl = 'https://ceesodd.app.n8n.cloud/webhook-test/e14414f0-2dcb-4261-9b72-921060aeca94';
      }
      
      const response = await fetch(webhookUrl, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(payload)
      });
      
      removeTypingIndicator();
      
      if (!response.ok) {
        if (response.status === 404) {
          appendChatBubble("De n8n-webhook is momenteel niet actief of het scenario staat uit. Controleer of de workflow geactiveerd is in n8n.", "error");
        } else {
          appendChatBubble(`De webhook reageerde met status ${response.status}. Probeer het later opnieuw.`, "error");
        }
        return;
      }
      
      // Verwerk het antwoord
      let responseText = '';
      const contentType = response.headers.get('content-type') || '';
      
      if (contentType.includes('application/json')) {
        const json = await response.json();
        
        // Zoek naar tekstinhoud in het JSON antwoord op basis van n8n-structuur
        if (typeof json === 'string') {
          responseText = json;
        } else if (Array.isArray(json) && json.length > 0) {
          const first = json[0];
          responseText = typeof first === 'string' ? first : (first.output || first.response || first.text || first.message || JSON.stringify(first));
        } else {
          responseText = json.output || json.response || json.text || json.message || json.result || json.chatOutput || JSON.stringify(json);
        }
      } else {
        responseText = await response.text();
      }
      
      if (!responseText) {
        responseText = "Ik heb geen antwoord ontvangen van de assistent. Controleer het n8n-scenario.";
      }
      
      appendChatBubble(responseText, 'assistant');
      
    } catch (error) {
      removeTypingIndicator();
      console.error('Error communicating with n8n chatbot:', error);
      appendChatBubble("Er is een netwerkfout opgetreden bij het verbinden met de AI-assistent. Controleer of de webhook-server actief is.", "error");
    }
  };

  // Event-listeners registreren
  document.getElementById('ai-chat-launcher')?.addEventListener('click', window.toggleAiChat);
  document.querySelector('.ai-chat-close')?.addEventListener('click', window.toggleAiChat);
  document.getElementById('ai-chat-input-form')?.addEventListener('submit', window.sendAiMessage);
})();
```

---

## Stap 4: Aanpassen voor de Nieuwe Website

Wanneer de agent deze chatbot op een andere website plaatst, moeten er een paar cruciale dingen worden aangepast om ervoor te zorgen dat de chatbot de juiste context heeft en naar de juiste backend stuurt.

### 1. Webhook URL's wijzigen
Zoek in de JavaScript-code naar `webhookUrl` in de functie `sendAiMessage`:
- Vervang de live-URL (`https://ceesodd.app.n8n.cloud/webhook/e14414f0-2dcb-4261-9b72-921060aeca94`) door de live webhook van het n8n-scenario van de nieuwe website.
- Vervang de test-URL (`https://ceesodd.app.n8n.cloud/webhook-test/e14414f0-2dcb-4261-9b72-921060aeca94`) door de bijbehorende test-webhook van n8n.

### 2. Onderwerpen (Categorieën) aanpassen
In het object `CHAT_CATEGORIES` in JavaScript zijn momenteel drie onderwerpen gedefinieerd (`planning`, `kennis`, `systeem`). 

Pas deze naar wens aan. Bijvoorbeeld voor een webshop:
```javascript
const CHAT_CATEGORIES = {
  bestelling: {
    label: 'Bestellingen',
    emoji: '📦',
    desc: 'Status van bestellingen, verzending en retouren',
    cssClass: 'bestelling',
    promptPrefix: '[CONTEXT: Deze vraag gaat over BESTELLINGEN. Geef informatie over levertijden en het retourbeleid.]'
  },
  producten: {
    label: 'Productinformatie',
    emoji: '🔍',
    desc: 'Vragen over specificaties, voorraad en maten',
    cssClass: 'producten',
    promptPrefix: '[CONTEXT: Deze vraag gaat over PRODUCTEN. Geef gedetailleerde antwoorden op basis van de productcatalogus.]'
  }
};
```
> **Opmerking:** Zorg ervoor dat je ook de bijbehorende CSS-klassen (zoals `.ai-chat-category-icon.planning` in Stap 2) en de welkomstreacties in de functie `selectCategory` aanpast.

### 3. Payload (Context & Statistieken) opschonen en aanpassen
In het originele script haalde de chatbot dynamische status-statistieken op uit de DOM van de pagina (zoals `count-live`, `count-test`, etc.) en stuurde de volledige state van de web-app mee onder `dashboardData`.

Voor een nieuwe website die deze elementen niet heeft, is deze code in Stap 3 al weggelaten uit de payload. Mocht de nieuwe website wél specifieke pagina-context of gebruikersgegevens (zoals een ingelogde gebruikers-ID of winkelwagen-inhoud) willen meesturen, dan kan dat in de payload als volgt worden toegevoegd:

```javascript
const payload = {
  message: augmentedMessage,
  chatInput: augmentedMessage,
  question: text,
  category: selectedCategory || 'onbekend',
  categoryLabel: cat ? cat.label : 'Geen categorie',
  sessionId: getChatSessionId(),
  
  // Optionele extra context van de nieuwe site:
  pageUrl: window.location.href,
  pageTitle: document.title,
  // userContext: ingelogdeGebruikerInfo
};
```
#### Belangrijk voor de n8n-workflow:
Zorg ervoor dat het gekoppelde n8n-scenario is voorbereid op het ontvangen van deze nieuwe payload-velden!
