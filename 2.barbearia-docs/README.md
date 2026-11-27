# Barbearia Navalha de Ouro — o fluxo do agendamento

## Estrutura de pastas

```
barbearia/
└── docs/
    ├── fluxo.drawio   ← o diagrama editável (abre no Draw.io)
    ├── fluxo.png      ← o diagrama exportado
    └── README.md
```

## Como abrir

- **Editar:** em https://app.diagrams.net, vá em *File → Open from → Device* e escolha `fluxo.drawio`.
  Se tiver o Draw.io instalado, é só dar dois cliques no arquivo. No VS Code, a extensão *Draw.io Integration*
  também abre o arquivo.
- **Exportar de novo depois de mexer:** *File → Export as → PNG* → marque *Border width: 20* → salve como `docs/fluxo.png`.

## O diagrama

| Tipo | Forma | Nós |
|---|---|---|
| Início | oval (azul-claro) | Cliente |
| Telas | retângulo | Página inicial, Serviços, Como agendar, Conversa no WhatsApp |
| Decisão | losango (amarelo-claro) | Tem horário na data escolhida? |
| Fim | oval (verde-claro) | Horário marcado |

| # | De → Para | Texto da seta |
|---|---|---|
| 1 | Cliente → Página inicial | acessa o site |
| 2 | Página inicial → Serviços | menu "Serviços" |
| 3 | Serviços → Como agendar | escolhe o corte |
| 4 | Página inicial → Como agendar | botão "Agendar" (atalho) |
| 5 | Como agendar → Tem horário? | escolhe a data |
| 6 | Tem horário? → Conversa no WhatsApp | sim |
| 7 | Tem horário? → Como agendar | não: escolhe outra data |
| 8 | Conversa no WhatsApp → Horário marcado | confirma o horário |

## Checklist do "Confira"

- [x] **Pelo menos 5 nós**: são 7.
- [x] **Pelo menos 6 conexões**: são 8.
- [x] **Toda seta tem um texto**: as 8 setas têm texto (tabela acima).
- [x] Pedidos do enunciado: o início "Cliente" e o fim "Horário marcado" são ovais, as telas são retângulos
  e a decisão é um losango. O "sim" leva ao WhatsApp e o "não" volta para "Como agendar".
- [x] Salvo como `barbearia/docs/fluxo.drawio` e exportado como `fluxo.png`.
