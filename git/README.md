# 🚀 RottaAI — Logística Inteligente

Sistema SaaS de logística de entregas com otimização automática de rotas por IA.

## 📂 Estrutura

```
├── admin/              → Painel Administrativo
│   └── index.html
├── entregador/         → App Mobile (PWA) do Entregador
│   ├── index.html
│   ├── sw.js
│   ├── manifest.json
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## 🌐 Links (Netlify)

| App | URL |
|---|---|
| Admin | https://rottaai.netlify.app |
| Entregador | https://rottaai-app.netlify.app |

## 🔐 Credenciais

**Admin:** `admin` / `2024`
**Entregador:** Login individual criado pelo admin

## 🛠️ Stack

- **Frontend:** HTML5, CSS3, JavaScript (vanilla)
- **Backend:** Supabase (PostgreSQL + Realtime + Storage)
- **Mapa:** Leaflet.js + OpenStreetMap
- **Geocoding:** Nominatim (OpenStreetMap)
- **PWA:** Service Worker + Web App Manifest
- **Deploy:** Netlify (2 sites separados)

## ✅ Funcionalidades

### Admin
- Dashboard com KPIs em tempo real
- Gestão de entregas e entregadores
- Mapa ao vivo com rastreamento
- Otimização de rotas (Nearest Neighbor TSP)
- Chat com entregadores
- Histórico com fotos de comprovante
- Relatórios exportáveis (CSV/PDF)

### Entregador (PWA)
- Login individual
- Pesquisa de endereços com geocodificação
- Otimização automática de sequência
- Navegação GPS (Google Maps / Waze)
- Foto de comprovante de entrega
- Histórico por data (estilo Circuit)
- Chat com admin
- Instalável no telemóvel

## 📊 Supabase

Tabelas: `drivers`, `stops`, `messages`, `trips`
Storage: bucket `proofs` (fotos de comprovante)
Realtime ativado em todas as tabelas.
