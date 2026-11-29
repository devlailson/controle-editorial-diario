# Roadmap — Daily Editorial Tracker

**Horizonte:** 30 dias — Dia 0: 28/11/2026 · Dia 30: ~28/12/2026  
**Objetivo:** evoluir a versão gratuita com melhorias incrementais até consolidar a linha PRO.

## Princípios

- Cada versão deve ser utilizável por si só, sem depender da próxima.
- A versão gratuita continua útil: nada de recursos essenciais bloqueados ("crippleware").
- Nenhum dado é enviado a serviços externos sem consentimento explícito.
- Toda release passa pelo mesmo checklist: versão, readme, traduções, tag no GitHub e SVN no wordpress.org.

## Fases

| Versão | Quando | Entrega principal | Status |
| --- | --- | --- | --- |
| **1.3.0** | Dia 7 | Filtros por categoria/tag e por tipo de conteúdo; datas no relatório | Planejado |
| **1.4.0** | Dia 14 | Metas por equipe e widget do dashboard configurável | Planejado |
| **1.5.0** | Dia 21 | Visão semanal/mensal com gráficos; exportação agendada e histórico de relatórios | Planejado |
| **1.6.0** | Dia 27 | Multisite, papéis/permissões customizadas e endpoint REST somente leitura | Planejado |
| **2.0.0 PRO** | Dia 30 | Consolidação PRO: white-label, licenças, suporte prioritário e documentação | Planejado |

## Detalhes

### 1.3.0 — Filtros mais úteis
- Filtrar por categoria e tag, além de status e período.
- Incluir tipos de conteúdo selecionáveis (posts, páginas, custom post types).
- Mostrar o período selecionado de forma explícita no topo da tabela.

### 1.4.0 — Metas por equipe
- Criar grupos de autores com meta compartilhada.
- Widget do dashboard com período, status e métrica configuráveis.
- Ajustes de acessibilidade nos filtros e na tabela.

### 1.5.0 — Períodos e histórico
- Alternar entre visão diária, semanal e mensal com gráfico simples.
- Agendar exportação CSV via WP-Cron (diária/semanal).
- Histórico dos relatórios gerados, com download posterior.

### 1.6.0 — Escala
- Suporte a multisite com relatório por site.
- Papéis e capabilities próprias para visualizar/exportar.
- Endpoint REST somente leitura para consumir os dados do relatório.

### 2.0.0 PRO
- Reunir os recursos avançados em uma edição PRO com licenciamento.
- White-label (nome, ícone e textos personalizados).
- Documentação de instalação, configuração e perguntas frequentes.
- Página de apresentação e onboarding para novos usuários.

> Atenção: manter o plugin do diretório WordPress.org plenamente funcional. A comunicação sobre a versão PRO deve ser informativa, sem bloquear funcionalidades já existentes na versão gratuita.

## Fora do escopo (por enquanto)

- Edição de posts diretamente pelo relatório.
- Integrações com redes sociais ou APIs de terceiros.
- Interface pública (front-end) de relatórios.

## Checklist de release

- [ ] Bump de versão no cabeçalho e na constante do plugin.
- [ ] `Tested up to` conferido na API do WordPress.
- [ ] `readme.txt`: `Stable tag`, changelog e upgrade notice.
- [ ] `.pot` / `.po` / `.mo` sincronizados.
- [ ] `php -l` e revisão do diff.
- [ ] Commit e tag no GitHub.
- [ ] `trunk` e `tags/<versão>` atualizados no SVN do wordpress.org.
- [ ] Validação na API pública do plugin.
