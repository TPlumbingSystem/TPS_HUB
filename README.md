# Taió Plumbing System — Hub

**Versão 1.0** · Projeto *Taió Plumbing System* (Mestrado em Geologia, UFSC)

🔗 **Acesso:** <https://tplumbingsystem.github.io/TPS_HUB/>

Página inicial estática que reúne as aplicações web do projeto de modelagem do sistema intrusivo de Taió (SC).

## Conteúdo

Oito cartões de acesso, quatro por linha (duas linhas):

| Linha | Aplicação | Descrição |
|---|---|---|
| 1 | **Webmap** | Mapa Leaflet em tela cheia com geologia, estruturas, poços, geoquímica e camadas de referência |
| 1 | **Dashboard** | Painel geoquímico: diagramas de classificação, critérios de Peate, ETR, Harker e mapa sincronizado |
| 1 | **Seção 2D livre** | Até duas seções traçadas por você sobre o mapa, com relevo, camadas, intrusivas, estruturas, pontos de campo e geoquímica; exporta a figura. Leva à *Seção regional* |
| 1 | **Modelo 3D interativo** | Bloco 3D com topografia, unidades, soleiras/diques e ferramenta de corte |
| 2 | **Zoom 3D** | Blocos 3D de detalhe (Bela Vista, Pechincha, Domínio norte e Domínio sul; o Horst em página própria) com corte nos eixos X/Y |
| 2 | **3D regional** | Panorama 3D do norte de SC com relevo, lineamentos, poços, rosetas de direção e o bloco da Bacia do Paraná (camadas dos poços ANP; botão *Abrir seção dos poços*) |
| 2 | **Modelo Plumbing System** | Modelo fotorealista (texturas geradas por IA, ilustrativas; botão para o Modelo Evolutivo) com os grupos Alto-Ti e Baixo-Ti; geometria em profundidade esquemática e ordem de corte como hipótese de trabalho. Repositório próprio |
| 2 | **GeoWorld** | Paleomapa animado (Taió de 300 Ma até hoje), correlação exploratória Paraná–Etendeka. Repositório próprio |

Inclui ainda a síntese da identidade visual do projeto (paleta, regras de uso e tipografia).

## Todos os produtos do projeto

| Produto | O que é |
|---|---|
| [Hub](https://tplumbingsystem.github.io/TPS_HUB/) | Página inicial |
| [Webmap](https://tplumbingsystem.github.io/TPS_WEBM/webmap_taio.html) | Mapa interativo |
| [Dashboard geoquímico](https://tplumbingsystem.github.io/TPS_DASH/dashboard_geoquimico.html) | Diagramas e mapa sincronizados |
| [Seção 2D livre](https://tplumbingsystem.github.io/TPS_SEC2D/secao_livre.html) | Seções transversais traçadas sobre o mapa |
| [Seção regional](https://tplumbingsystem.github.io/TPS_SEC2D/secao_regional.html) | Esquema da Bacia do Paraná e seção dos poços ANP de SC |
| [Modelo 3D](https://tplumbingsystem.github.io/TPS_MOD3D/viewer_3d_taio.html) | Bloco 3D com corte |
| [Modelo Plumbing System](https://thubaraleii.github.io/modelo_plumbing_system/modelo_plumbing_system.html) | Grupos Alto-Ti e Baixo-Ti |
| [Modelo Evolutivo](https://thubaraleii.github.io/paleo_evolution/modelo_evolutivo.html) | Animação da colocação das intrusivas (hipótese de trabalho) |
| [Zoom 3D](https://thubaraleii.github.io/ZOOM3D/zooms_3d_taio.html) | Recortes de detalhe e Horst esquemático |
| [3D regional (panorama)](https://thubaraleii.github.io/PANORAMA/panorama_3d_taio.html) | Norte de Santa Catarina, rosetas e o bloco da Bacia do Paraná (seção dos poços) |
| [Paleomapa](https://thubaraleii.github.io/geoword/reconstrucao_regional.html) | Posição de Taió de 300 Ma até hoje |

## Identidade visual

| Cor | Hex | Uso |
|---|---|---|
| Deep Navy | `#071729` | Fundo principal |
| Geological Blue | `#0C2945` | Painéis e fundo secundário |
| Signal Cyan | `#13BBE6` | Destaques da interface |
| Magma Red | `#FF493D` | Reservado a intrusões e condutos magmáticos |
| Strata White | `#F1F5F9` | Texto sobre fundo escuro |
| Rock Grey | `#71869A` | Texto secundário |

Tipografia: Montserrat (títulos), Inter (texto), IBM Plex Mono (dados).

## Idioma

O botão **EN / PT** alterna a página entre português e inglês; o padrão é sempre o português; o inglês é repassado aos aplicativos pelo parâmetro `?lang=en`. Cada aplicativo traz também o botão **← Hub** para voltar a esta página.

## Uso

Abra `index.html` no navegador ou acesse a versão publicada (GitHub Pages). Não requer instalação nem servidor.

## Estrutura

```
index.html        página do hub
assets/           logotipo, símbolo e ícones
```

## Referências

1. Müller, C. (2018). *Caracterização petrográfica e geoquímica de rochas intrusivas do Grupo Serra Geral no município de Taió, Santa Catarina, Brasil*. Trabalho de Conclusão de Curso (Geologia), Universidade Federal de Santa Catarina, Florianópolis. Orientador: B. L. Waichel; coorientador: L. Del Mouro.
2. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
3. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
4. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
5. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
6. Mapzen / Amazon Web Services. **Terrain Tiles** (formato Terrarium). <https://registry.opendata.aws/terrain-tiles/>
7. OpenStreetMap contributors. **OpenStreetMap**. <https://www.openstreetmap.org/copyright>
8. CPRM/SGB — Serviço Geológico do Brasil. **Geologia e Recursos Minerais do Estado de Santa Catarina — Mapa Geológico 1:500.000 (SIG SC)**. <https://geosgb.sgb.gov.br>
9. ANP — Agência Nacional do Petróleo, Gás Natural e Biocombustíveis. **Dados abertos — poços**. <https://www.gov.br/anp>

## Licença e uso

- **Código** (scripts de geração e JavaScript das páginas): licença **MIT** — ver [`LICENSE`](LICENSE).
- **Produtos gerados** (HTML, figuras, tabelas derivadas): **CC BY 4.0** — uso, adaptação e redistribuição permitidos com atribuição ao autor.
- **Dados de terceiros** incorporados mantêm as licenças e os termos das fontes originais (tabela em *Créditos e fontes de dados*).
- Os modelos são **interpretativos** e dependem da qualidade e da densidade dos dados de entrada; **não substituem** estudo geológico, hidrogeológico ou geotécnico de detalhe, nem devem ser usados como base única para decisões de engenharia, perfuração ou licenciamento.
- Fornecido “como está”, sem garantias de qualquer tipo.

Bibliotecas e ferramentas de terceiros, com suas licenças: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Créditos e fontes de dados

| Fonte | Uso | Termos |
|---|---|---|
| Levantamento de campo do autor | Pontos, estruturas, lineamentos e MDE de drone | CC BY 4.0 (autor) |
| Geoquímica de rocha total — LABLAM/UFSC, com participação do autor e de Caroline Müller | Amostras e classificação Alto/Baixo-Ti; 17 amostras publicadas em Müller (2018), analisadas no Acme Analytical Laboratories (Vancouver) | Citar Müller (2018) junto com este projeto |
| CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000 (SIG SC) | Geologia, falhas, fraturas e diques | Dados abertos CPRM/SGB — citar a fonte |
| ANP — tabela de poços (dados abertos) | Posição e profundidade total dos poços | Dados abertos ANP — citar a fonte |
| CPRM (2013) — Mapa Hidrogeológico de Santa Catarina | Poços do Sistema Aquífero Guarani | Citar a fonte |
| Compilação de poços ANP/CPRM do projeto PMP | Topos de unidade e intervalos intrusivos | Citar a ANP e a CPRM |
| AWS Terrain Tiles (Terrarium) | Relevo e batimetria regionais | SRTM e GMTED2010: cortesia do U.S. Geological Survey. ETOPO1: NOAA (não usar para navegação) |
| OpenStreetMap | Rios, estradas e localidades | ODbL 1.0 — © OpenStreetMap contributors |
| OpenStreetMap (mapa padrão) | Mapa base | © OpenStreetMap contributors |
| CARTO | Mapas base | © OpenStreetMap contributors © CARTO |
| OpenTopoMap | Mapa base de relevo | © OpenStreetMap contributors, SRTM; estilo © OpenTopoMap (CC-BY-SA) |
| Esri World Imagery | Imagem de satélite | Termos da Esri. Tiles © Esri — Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community |

## Agradecimentos

A **Caroline Müller**, pelos dados de laboratório do LABLAM/UFSC, produzidos com a participação dela e do autor. Segundo Müller (2018), as saídas de campo, as análises químicas e as lâminas daquele trabalho tiveram apoio financeiro da Repsol.

## Como citar

> JESUS, A. H. de. **Taió Plumbing System — Hub**, versão 1.0. 2026. Projeto *Taió Plumbing System* — Mestrado em Geologia, UFSC. Disponível em: <https://tplumbingsystem.github.io/TPS_HUB/>.

## Autoria

**Afonso Henrique de Jesus** — Mestrado em Geologia, Universidade Federal de Santa Catarina (UFSC).
Projeto: *Architecture and Geochemical Evolution of the Taió Intrusive Plumbing System* (Taió, SC — Bacia do Paraná).

## Alterações de 26/12/2026

Card "Seção 2D" passou a apontar para a **Seção 2D livre**; Zoom 3D só com detalhe; Dashboard com volumes, estereograma e rosetas. O Modelo Plumbing System ganhou o botão "Seção 2D ↗".

## Alterações de 27/12/2026

Grade de 4 cartões por linha. O modelo fotorealista passou para o cartão Plumbing System (repositório próprio) e o Paleomapa para o GeoWorld (repositório próprio); o Modelo Evolutivo ficou acessível pelo próprio modelo fotorealista; saíram os atalhos que repetiam essas páginas dentro do Zoom 3D e do 3D regional. O recorte regional dos furos foi incorporado ao 3D regional como bloco da Bacia do Paraná. Nova página *Seção regional* (esquema de Milani e Zalán, 1998, digitalizado, e seção dos poços ANP).
