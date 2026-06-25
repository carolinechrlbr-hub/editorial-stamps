# Editorial Stamps Design System (ESDS)

Um padrão visual aberto para a revisão editorial profissional — uma biblioteca de carimbos digitais para **Adobe Acrobat**, **PDF-XChange Editor** e demais ferramentas de revisão de PDF, mais o design system que a sustenta.

Feito para revisores, preparadores de texto, copidesques, diagramadores, designers editoriais, QA editorial, produtores, localizadores e equipes do PNLD.

**Recurso público e gratuito — sem fins comerciais.**

---

## 🌐 Site / Demo

Abra `index.html` (seletor de idioma) ou vá direto:

- **Português:** `pt/index.html`
- **English:** `en/index.html`

Cada idioma traz três páginas: a **home**, a **biblioteca de carimbos** (270+ carimbos em 14 disciplinas) e o **design system** completo.

## 📁 Estrutura

```
index.html          → seletor de idioma (PT / EN)
pt/                  → versão em português
  index.html        → home
  biblioteca.html   → catálogo de carimbos
  sistema.html      → design system
  support.js        → runtime
en/                  → versão em inglês (mesma estrutura)
```

## 🏷️ Os carimbos

São 14 disciplinas editoriais, cada uma com seu matiz (construído em OKLCH, todas aprovadas em WCAG AA): Revisão Linguística, Preparação de Texto, Diagramação, Produção Editorial, QA, Referências, Imagens, Tabelas, Gráficos, Acessibilidade, Aprovação, Pendências, Erro Crítico e PNLD.

No catálogo você pode **buscar**, **filtrar por disciplina**, alternar a **densidade** (compacto / padrão / expandido), **copiar o ID** (ex.: `REV_Crase`) e **baixar** cada carimbo em **SVG**, **PNG transparente** ou **PDF** — individualmente ou em lote (`.zip`).

### Importar no Adobe Acrobat

1. Baixe o carimbo em **PDF** (formato que o Acrobat usa para carimbos personalizados).
2. No Acrobat: **Ferramentas ▸ Carimbo ▸ Carimbos personalizados ▸ Criar ▸ Procurar** → selecione o PDF.
3. O carimbo fica disponível na sua paleta. O PNG transparente também funciona em ferramentas que aceitam imagem.

## 🚀 Publicar com GitHub Pages

Em **Settings ▸ Pages**, selecione a branch `main` e a pasta `/ (root)`. Em cerca de um minuto o site fica no ar em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## 📄 Licença

Documentação e carimbos sob **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** — use, adapte e redistribua, inclusive comercialmente, desde que com atribuição. Veja [`LICENSE`](LICENSE).

Tipografia **IBM Plex** (SIL OFL) · Ícones **Material Symbols** (Apache 2.0).

## ✍️ Créditos

Desenvolvido por **Caroline Chiarelli**
✉️ carolinechrlbr@gmail.com · 🔗 [LinkedIn](https://www.linkedin.com/in/carolinechiarelli/)

Contribuições são bem-vindas.
