# Clínica Sul

Sistema web de gestão clínica desenvolvido em **React** com **Vite**, focado no controlo de pacientes, médicos, agendamentos de consultas e indicadores iniciais.

## Funcionalidades
- **Autenticação:** ecrã de login com proteção de rotas privadas.
- **Início:** indicadores gerais (consultas, pacientes, médicos e pendentes) e tabela de próximas consultas.
- **Pacientes:** registo, listagem, edição e remoção de pacientes.
- **Médicos:** gestão de médicos (nome, especialidade, CRM, CEP/cidade) com filtro e busca.
- **Agendamentos:** marcação, edição e remoção de consultas, filtro por médico e aviso não bloqueante de feriados via BrasilAPI.

## Tecnologias
- React e Vite
- CSS (`src/App.css`)
- Integração com API externa (BrasilAPI)

## Como executar o projeto
```bash
npm install
npm run dev
'''
