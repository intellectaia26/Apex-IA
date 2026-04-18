# Apex IA

Leitor inteligente de corridas de kart. Importa PDFs de cronometragem do LapTime, organiza os dados automaticamente e gera relatórios em Excel.

**Intellecta IA · Antigravity**

---

## Funcionalidades

- **Importação de PDFs** — Arraste um ou mais PDFs de cronometragem e os dados são extraídos automaticamente (posições, tempos, melhor volta, traçado, etc.)
- **Organização por campeonato** — Agrupe corridas em campeonatos ou classifique como baterias avulsas
- **Estatísticas do ano** — Total de corridas, vitórias, pódios (top 5) e melhor volta no último traçado, com seletor de ano (2024–2026)
- **Gráficos** — Evolução de posições, distribuição de resultados, corridas por mês e melhor volta por traçado
- **Exportação em Excel** — Baixe um `.xlsx` com aba separada por mês
- **Perfil do piloto** — Nome, número e foto de perfil personalizáveis
- **Cores do macacão** — Tema visual totalmente customizável (cor principal, destaque e acento)

## Como funciona

O app funciona 100% no navegador — sem backend, sem servidor. O PDF é processado pelo [PDF.js](https://mozilla.github.io/pdf.js/) e o Excel gerado pelo [SheetJS](https://sheetjs.com/). Dados ficam em sessão (exceto configurações de perfil e campeonatos, que persistem no `localStorage`).

## Deploy

Site estático — pode ser hospedado em qualquer CDN (Vercel, Netlify, GitHub Pages).

## Licença

Uso privado. © Intellecta IA.
