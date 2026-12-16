# Agendamento Corporativo — Pré-Reservas Técnicas com Anexos

> Aplicação web full-stack (Node.js + React) para gerenciamento de pré-reservas de atendimentos técnicos, controle de horários concorrentes, envio de documentos em PDF/imagem e painel administrativo com autenticação Google.

**Status:** `MVP / Parcial`

---

## O que você consegue fazer com esta ferramenta (Onde aplicar)

Construído para organizar o agendamento de atendimentos técnicos de engenharia com envio prévio de documentação, este modelo de pré-reserva com trava de concorrência pode ser adaptado para diversas rotinas operacionais:

- **Shoppings e centros comerciais:** agendamento controlado de docas de carga e descarga, vistorias técnicas de entrega de lojas ou liberações de obras noturnas com anexo obrigatório de projetos em PDF.
- **Consultorias de engenharia e manutenção:** marcação de visitas técnicas em campo com formulário validado e upload prévio de plantas, laudos ou fotos do local.
- **Operações internas e serviços agendados:** reserva de salas técnicas, auditórios ou janelas de manutenção preventiva evitando conflitos quando dois solicitantes escolhem o mesmo horário.

---

## Principais Funcionalidades

- **Reserva de horários com trava de concorrência:** evita dupla reserva no mesmo horário quando várias solicitações chegam ao mesmo tempo.
- **Envio de documentação técnica:** aceita anexo em PDF ou imagem (até 4 MB) vinculado ao agendamento, com limpeza automática em caso de falha.
- **Painel administrativo protegido:** login Google + JWT para a equipe de gestão acompanhar e administrar as pré-reservas.
- **Formulário dinâmico por Markdown:** suporta leitura estruturada de checklists técnicos com salvamento automático de progresso.

---

## Arquitetura e Destaques Técnicos

- **Backend Node.js/Express focado em consistência:** utiliza exclusão mútua assíncrona (`async-mutex`) ao gravar reservas no arquivo JSON, validação de token Google no servidor para administradores e tratamento de uploads com identificadores únicos.
- **Frontend React responsivo:** valida campos em tempo real, aplica máscaras e consome a API REST separada por datas, horários, reservas e anexos.

---

## Como Executar (Resumo)

1. Instale as dependências no backend e no frontend (`cd backend && npm install` e `cd frontend && npm install`).
2. Configure as variáveis de ambiente (`REACT_APP_API_URL` e credenciais Google OAuth do painel admin).
3. Inicie o backend (`npm start` na pasta `backend`) e o frontend (`npm start` na pasta `frontend`).

---

## Limitações Conhecidas e Próximos Passos

- A agenda atual usa 5 datas fixas configuradas para testes (não gera automaticamente dias úteis futuros) e o login Google está ativo apenas para administradores (removido do fluxo público de clientes).
- A regra atual de expiração em 24h precisa ser ajustada para não cancelar reservas já confirmadas, além de migrar a persistência de arquivo JSON para banco relacional e restaurar o arquivo de checklist técnico.
