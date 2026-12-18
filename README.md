# Onde Toca 🎶

**Descubra onde seus artistas favoritos tocam com mais frequência, quanto custa o ingresso em cada lugar, e receba um plano de viagem pronto.**

Você entra com o link do seu perfil Spotify ou YouTube (playlists públicas) ou com uma lista de artistas. O site cruza os artistas com agendas de shows e festivais, mostra o ranking de cidades/países com o preço médio de ingresso (moeda local, taxas de venda, câmbio) e monta o roteiro com links afiliados (voos, hospedagem, ingressos) que mantêm o serviço gratuito para quem usa.

- **Status:** Fase 0 (especificação e setup)
- **Roadmap:** [docs/roadmap.md](docs/roadmap.md)
- **Plano completo:** https://wajo.ai/d/f0b2b641-fd03-458d-b0e3-bb81b8bd9b03
- **Prova de conceito (mapa RDGM):** https://wajo.ai/d/626a8166-5ec2-4d4b-89b0-76dd43e8a5c3
- **Demo embutida:** `sample/artists-rdgm.json`

## Jornada do usuário (MVP)

1. Entrada: perfil Spotify/YouTube (playlists públicas) ou lista de artistas (colar/CSV)
2. Leitura das playlists e contagem de artistas
3. Cruzamento com agendas de shows e festivais
4. Ranking de cidades + preço médio de ingresso (sempre "a partir de", com data da verificação)
5. Plano de viagem: datas sugeridas, cluster de shows, voos e hospedagem com links afiliados
6. Alerta opcional quando um artista da lista anuncia show novo

## Princípios

- FOSS (MIT), GitHub Pages, zero cadastro: nenhum dado pessoal guardado
- APIs oficiais, nunca scraping de dados pessoais
- Cobertura de festivais por curadoria onde as APIs de eventos são fracas (Ásia, América do Sul)

## Licença

MIT
