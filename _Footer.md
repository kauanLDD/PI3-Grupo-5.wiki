## Requisitos Funcionais
- [x] **RF-01** — Receber as imagens de tomografia
- [ ] **RF-02** — Trazer métricas da decisão do modelo sobre o resultado entregue
- [ ] **RF-03** — Ter uma interface para a aplicação
- [ ] **RF-04** — Cadastrar os dados do paciente no banco para o modelo fazer a análise
- [ ] **RF-05** — Trazer como saída a fatia com o nódulo circulado e o porquê do resultado
- [ ] **RF-06** — Ser estável e não oscilante
- [ ] **RF-07** — Salvar o histórico de consulta daquela instância, daquela TC
- [ ] **RF-08** — Login do médico para segurança
- [ ] **RF-09** — Pesquisa de protocolo para o médico acessar protocolos anteriores
- [ ] **RF-10** — Acesso ao histórico e emissão de relatórios pelo médico
- [ ] **RF-11** — Paciente ter acesso e rastreio do exame usando CPF e protocolo
- [ ] **RF-12** — Baixar o resultado do exame dado pelo modelo e poder enviar para outros médicos

---

## Requisitos Não Funcionais

- [ ] **RNF-01** — Aceitar imagens de diagnóstico de diferentes máquinas
- [ ] **RNF-02** — Tempo de resposta rápido
- [ ] **RNF-03** — Modo escuro
- [ ] **RNF-04** — Interface intuitiva
- [ ] **RNF-05** — Dashboard com resultados das decisões
- [ ] **RNF-06** — Login simplificado para médicos com Google
- [ ] **RNF-07** — Login para o paciente, sem precisar buscar o protocolo manualmente
- [ ] **RNF-08** — Chat em tempo real para falar com o hospital
- [ ] **RNF-09** — Não exibir o resultado on-line ao paciente se for ruim; nesse caso, orientar reconsulta. Se for bom, exibir normalmente
- [ ] **RNF-10** — Agenda integrada com os próximos exames
- [ ] **RNF-11** — Atualizar o modelo sem derrubar o sistema, e de forma rápida
- [ ] **RNF-12** — Chat entre os médicos colaboradores

---

## Requisitos de Domínio

- [ ] **RD-01** — Não permitir vazamento de dados sensíveis dos pacientes
- [ ] **RD-02** — Garantir anonimização ou pseudonimização dos dados usados pelo modelo
- [ ] **RD-03** — Restringir o acesso aos exames conforme o perfil do usuário
- [ ] **RD-04** — Garantir que apenas médicos autorizados tenham acesso aos dados clínicos
- [ ] **RD-05** — Garantir conformidade com a LGPD
