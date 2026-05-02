BARROS INTEL — V14 — MULTI-PERFIL + AUDITORIA + MAPA REAL PRINCIPAL
====================================================================

Arquivos:
- index.html       : cadastro do cliente (NAO ALTERADO)
- beneficios.html  : vouchers + contato com pizzaria (V13)
- admin.html       : painel ADM com 21 abas + tela operador (V14)
- config.js        : Firebase real (NAO ALTERADO)

Acesso:
- Cliente:    /
- Beneficios: /beneficios.html
- ADM:        /admin.html

====================================================================
COMO ENTRAR (V14)
====================================================================

1) ACESSO MASTER (super_admin de emergencia)
   Usuario: (deixe em branco)
   Senha:   barros2025

2) ACESSO POR USUARIO (criado pelo super_admin)
   Usuario: nome de usuario
   Senha:   senha cadastrada

====================================================================
PERFIS E PERMISSOES
====================================================================

SUPER_ADMIN
  - tudo
  - gerencia usuarios
  - ve auditoria
  - acessa banco / config
  - aba "Mapa Estrategico" (mapa antigo)

GERENTE
  - painel do gerente (visao consolidada)
  - mapa real
  - clientes, vouchers, validar voucher
  - campanhas, bairros, leads, IA
  - pode pausar campanhas
  - registra observacoes
  NAO PODE: remover dados, gerenciar usuarios, ver auditoria,
            mexer no banco, mensagens prontas, links rastreaveis

OPERADOR
  - tela propria minimalista (TELA OPERADOR)
  - so valida vouchers
  - ve promocao ativa do momento

====================================================================
LOGIN — COMO FUNCIONA
====================================================================

1. Senhas no Firebase com HASH SHA-256 (Web Crypto API)
2. Senha master "barros2025" hardcoded como fallback
   (caso Firebase caia ou usuarios sejam apagados por engano)
3. Sessao persiste em localStorage com perfil
4. Usuarios desativados (ativo=false) nao conseguem entrar
5. Toda acao gera registro em auditoria

====================================================================
NOVIDADES V14
====================================================================

1) MAPA REAL como PRIMEIRA aba do nav (carrega no login)

2) Mapa antigo renomeado para "Mapa Estrategico" — disponivel mas
   nao mais a aba inicial. So super_admin acessa.

3) PAINEL DO GERENTE (nova aba)
   KPIs: vouchers ativos, usados hoje, clientes captados hoje,
         campanhas ativas
   - Lista de campanhas em vigor (com botao pausar)
   - Top 5 bairros
   - Sugestoes da IA (resumo)
   - Ultimos leads Facebook
   - Campo de observacao operacional
   - Botoes de acao rapida (validar, mapa, leads, campanhas)
   - Refresh a cada 10 segundos

4) TELA DO OPERADOR
   - Layout proprio, full screen, fonte grande
   - Campo de busca destacado
   - Cards de voucher visualmente otimos pra balcao
   - Botao "VALIDAR USO" enorme e verde
   - Promocao ativa em destaque no topo
   - Sem nav, sem distracao

5) GESTAO DE USUARIOS (super)
   - Criar / desativar / reativar / remover usuarios
   - Resetar senha
   - Hash SHA-256 transparente

6) AUDITORIA (super)
   - Log completo de quem fez o que e quando
   - Logins, logouts
   - Validacoes de voucher (com nome do operador)
   - Campanhas pausadas/ativadas
   - Observacoes registradas
   - Criacao/remocao de usuarios

7) HEADER COM INFO DO USUARIO
   - Nome + perfil + botao Sair sempre visivel

====================================================================
COLECOES FIREBASE (V14 — completo)
====================================================================
clientes              cadastros principais
interesse_anonimo     visualizacoes sem cadastro
concorrentes          inteligencia de concorrencia
acessos               retornos de clientes
vouchers              V11 — vouchers gerados
bairros               V11 — taxa por bairro
campanhas_horario     V11 — campanhas dia/hora
sugestoes_ia          V11 — sugestoes persistidas
eventos               V11/V12/V13 — log de eventos
leads_facebook        V12 — leads do Facebook
usuarios              V14 — usuarios do sistema (com hash)
auditoria             V14 — log de acoes administrativas

====================================================================
PRIMEIROS PASSOS (super_admin)
====================================================================
1. Entre com (vazio) / barros2025
2. Va na aba "Usuarios"
3. Crie 1 gerente e 1+ operadores
4. Compartilhe usuario+senha com cada pessoa
5. Eles acessam a mesma URL com credenciais proprias
6. Voce ve tudo na aba "Auditoria"

====================================================================
GARANTIAS DE NAO-REGRESSAO
====================================================================
- Todas as 11 abas originais preservadas
- V11/V12/V13 100% funcionais
- inicializar(), mudarAba(), renderizarTudo() preservados
  (mudarAba foi interceptada via wrapper, sem perder a base)
- Telefones reais (V13) intactos
- Vouchers, leads, campanhas — tudo funcionando
- Mapa antigo (canvas) acessivel via "Mapa Estrategico"

====================================================================
HISTORICO
====================================================================
V6  — Base
V10 — Preview WhatsApp
V11 — Vouchers, Bairros, Campanhas Horario, Sugestoes IA
V12 — Leads Facebook
V13 — Mapa real (Leaflet) + Telefones reais + Funil controlado
V14 — Multi-perfil (super/gerente/operador) + Auditoria +
      Mapa real como aba principal (esta versao)
