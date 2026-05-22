# Medidor de Telhado — Cerâmica Gatto

Ferramenta web single-page de cálculo de telhado para a **Cerâmica Gatto** (36 anos no sul da Bahia — fabricante de telhas, lajotas e cobogós).

Calcula, em tempo real:

- Dimensões reais (casa + beirais independentes nos 4 lados)
- Área projetada e área real do telhado (com correção de inclinação)
- Inclinação em % e validação contra mínimo do modelo de telha
- Quantidade de telhas com margem de obra (5% / 10% / 15%)
- **Tipos de telhado**: 2 águas (gable) e 4 águas (hipped), com cumeeira encurtada e 4 espigões calculados em 3D
- Estimativa de cumeeiras, espigões, sub-cobertura, ripas, caibros, terças e parafusos
- Diagrama SVG (planta baixa) atualizando em tempo real, com hachuras 45° de cerâmica, cumeeira em vermelho, espigões em terracota tracejado e setas de caída
- Envio do orçamento direto pro WhatsApp da Gatto

---

## Estrutura

```
gatto-medidor/
├── medidordetelhasgatto.html    Aplicativo completo (HTML + CSS + JS embarcados)
├── robots.txt                    Liberado pra indexação
├── sitemap.xml                   Sitemap apontando pro domínio
├── .nojekyll                     Evita processamento Jekyll no GitHub Pages
└── README.md                     Este arquivo
```

Tudo embarcado num único `medidordetelhasgatto.html` — sem build, sem dependências locais. Fontes do Google Fonts (Archivo Black, DM Sans, JetBrains Mono).

---

## Como hospedar

### GitHub Pages

1. Crie um repositório (ex: `medidor-telhado`).
2. Faça upload dos 5 arquivos (incluindo o `.nojekyll`).
3. Em **Settings → Pages**, selecione branch `main` e pasta `/ (root)`.
4. Vai ficar disponível em `https://USUARIO.github.io/medidor-telhado/`.

### Domínio personalizado

Quando subir pra `medidor.ceramicagatto.com.br` (ou qualquer outro subdomínio), basta:

1. Criar registro **CNAME** no DNS apontando pro endereço do GitHub Pages.
2. Adicionar arquivo `CNAME` com o domínio dentro do repo.
3. Atualizar a URL no `sitemap.xml` e no `robots.txt`.

### Hospedagem alternativa (Vercel / Netlify)

Funciona sem nenhuma configuração — só arrastar a pasta inteira.

---

## Parâmetros editáveis no código

Dentro de `medidordetelhasgatto.html`, no bloco `<script>`:

**Catálogo de telhas** (`const TELHAS`):
```js
colonial:   { nome: 'Colonial',   porM2: 26, minIncl: 30 }
plan:       { nome: 'Plan',       porM2: 26, minIncl: 30 }
portuguesa: { nome: 'Portuguesa', porM2: 17, minIncl: 30 }
romana:     { nome: 'Romana',     porM2: 16, minIncl: 30 }
americana:  { nome: 'Americana',  porM2: 13, minIncl: 25 }
duplan:     { nome: 'Duplan',     porM2: 12, minIncl: 30 }
```

Os valores `porM2` e `minIncl` podem ser ajustados pra refletir o catálogo real da Gatto. Se quiser adicionar novos modelos, só duplicar a linha e adicionar uma `<option>` no `<select id="modeloTelha">`.

**WhatsApp da Gatto**:
```js
const WHATS_NUMBER = '5573999444820';
```

Trocar pelo número que a fábrica quiser receber as solicitações. Não usar 0800 nesse campo — só celular com DDD e DDI.

**Fórmulas usadas**:
- Largura real = largura + beiral esquerdo + beiral direito
- Comprimento real = comprimento + beiral frente + beiral fundo
- Área projetada = largura real × comprimento real
- Inclinação % = (altura cumeeira ÷ metade da **largura da casa**) × 100
- Fator de inclinação = 1 ÷ cos(arctg(altura ÷ metade da largura))
- Área real = área projetada × fator de inclinação
- Telhas = área real × telhas/m² × (1 + margem%)
- **2 águas**: cumeeira = comprimento real; sem espigões
- **4 águas**: cumeeira = comprimento real − largura real; 4 espigões diagonais 3D = 4 × √((largura/2 × √2)² + altura²)

---

## Notas de design

- Estética blueprint industrial + calor cerâmico
- Verde Gatto (`#1c4a2e`) + vermelho Gatto (`#c1342c`) + terracota (`#c4623a`)
- Tipografia: Archivo Black (display) + JetBrains Mono (números) + DM Sans (corpo)
- Grid de papel-milimetrado no fundo
- Diagrama SVG ao vivo com hachuras 45° simulando textura de telha

---

## Suporte

Cerâmica Gatto · Telhas, lajotas e cobogós · 36 anos no sul da Bahia
- 0800 703 3242
- (73) 99944-4820

---

*Projeto entregue por Lord Pedro.*
