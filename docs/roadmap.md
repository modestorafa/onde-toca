# Roadmap do Onde Toca

## Fase 0 — Especificação e setup (atual)
- [x] Repositório FOSS criado, licença MIT, README
- [ ] App na Spotify Web API (modo público) — precisa de conta Spotify com login próprio
- [ ] Chave da Ticketmaster Discovery API (grátis, portal de developers)
- [ ] Inscrição no programa de afiliados Kiwi.com

## Fase 1 — MVP com lista de artistas
Input de texto/CSV → cruzamento com eventos (Ticketmaster Discovery + Bandsintown) → ranking de cidades com nº de artistas e faixa de preço. Deploy no GitHub Pages. Demo inicial: o mapa RDGM.

## Fase 2 — Entrada por perfil Spotify/YouTube
Leitura de playlists públicas via API oficial, extração e contagem de artistas, sem guardar dados do usuário.

## Fase 3 — Preço médio de verdade
Dataset por país/cidade: ingresso típico por tipo de show (live house, arena, festival), taxas de venda por plataforma, câmbio diário, exibição com data da verificação.

## Fase 4 — Planejador de viagem
Cluster por datas (festival > show avulso), sugestão de janela de viagem, deep links de voos Kiwi e hospedagem com afiliado.

## Fase 5 — Monetização e divulgação
Links afiliados ativos, página "como financiamos", conteúdo orgânico, idiomas PT/EN/中文.

## Riscos vigiados
- APIs têm limites diários; cachear resultados
- Preço médio é estimativa com data, nunca preço atual
- APIs de eventos são fracas na Ásia e América do Sul: a camada de festivais curados cobre
- LGPD: nada de cadastro, nada guardado
