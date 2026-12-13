# AGENTS.md — personalizadoazure

Regras para agentes de IA e colaboradores neste repositório. Idioma de trabalho: pt-BR.

## ⚠️ Atenção: site real no ar
Este repositório é uma landing page de Páscoa **ativa nos anúncios**. Não altere `index.html`, `assets/`, `css/`, `js/`, `README.md` nem a visibilidade do repositório sem aprovação explícita do Coutinho. Qualquer mudança pode afetar campanha no ar e captação de leads.

## Objetivo
Landing page de campanha de cliente (personalizados), com formulário de captação e mensuração de conversões. Preservar funcionamento, copy, formulário e eventos exatamente como estão, salvo ordem expressa.

## Estrutura
- `index.html` — página da campanha (não tocar sem aprovação).
- `assets/`, `css/`, `js/` — mídia, estilos e scripts da página (não tocar sem aprovação).
- `README.md` — documentação existente do projeto (não tocar sem aprovação).
- `.github/workflows/security.yml` — Gitleaks somente leitura.
- HTML/CSS/JS estático, sem build. Não introduzir framework ou build sem aprovação.

## Convenções
- Commits em Conventional Commits (ex.: `docs:`, `ci(security):`, `fix:`).
- Textos visíveis em pt-BR.
- Mudanças pequenas, revisáveis e incrementais; não apagar nada sem aprovação.

## Segurança (inegociável)
- Nunca commitar `.env`, chave, token, senha ou qualquer segredo — nem em código, README, issue ou PR. Segredo vai para variáveis de ambiente / GitHub Secrets.
- Não expor dado de cliente: contato, lead, métrica ou detalhe de integração só entra se for público e autorizado. Nunca copiar valor de chave/token para relatório.
- Se encontrar segredo exposto, não copie o valor: reporte apenas arquivo e tipo e avise o Coutinho para rotacionar.
- Manter `.gitignore`, Gitleaks, secret scanning e push protection ativos.

## Aprovação prévia do Coutinho
Pedir aprovação antes de: publicar/deployar, apagar qualquer coisa, mudar visibilidade do repositório, enviar mensagem a terceiros, gastar dinheiro ou alterar qualquer arquivo do site no ar.

## Regras de tráfego e mensuração
- Decisão com janela de 7 dias: não julgar campanha/conjunto por um dia isolado; avaliar o período de 7 dias.
- Respeitar o teto de orçamento por cliente definido pelo Coutinho; nunca ultrapassar sem aprovação.
- Nunca pausar campanha/conjunto com ROAS positivo sem aprovação explícita.
- `Contact` é diferente de `Lead`: contato iniciado não é lead qualificado; não misturar os eventos nem as métricas.
- Todo evento de conversão deve ter `event_id` único (deduplicação entre navegador e servidor); nunca reutilizar `event_id`.
