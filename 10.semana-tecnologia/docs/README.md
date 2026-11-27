# Semana de Tecnologia do SENAC — kit de projeto

| Arquivo | O que é | Ferramenta |
|---|---|---|
| `../index.html` | Esqueleto da página (Aula 2) | HTML |
| `wireframe-computador-celular.png` / `.svg` | Wireframe do computador (1440) e do celular (375), lado a lado | Figma |
| `fluxo-inscricao.png` / `.drawio` | Fluxo da inscrição | Draw.io |

## Esqueleto → wireframe (cada seção aparece nos dois frames, na mesma ordem)

| Esqueleto (`index.html`) | Computador | Celular |
|---|---|---|
| `header` + `nav` | marca + 3 links | marca + botão ☰ (E) |
| `section#inicio` | título, frase, botões A e B, imagem | o mesmo, em uma coluna |
| `section#programacao` | 3 dias lado a lado + botão C | 3 dias empilhados + botão C |
| `section#palestrantes` | 4 cartões lado a lado | 4 cartões empilhados |
| `section#inscricao` | formulário + botão D | formulário + botão D |
| `footer` | rodapé | rodapé |

## Wireframe → fluxo (cada botão aparece como uma seta)

| Botão | Seta no fluxo |
|---|---|
| A — Ver programação | Início → Programação |
| B — Inscreva-se | Início → Formulário |
| C — Quero participar | Programação → Formulário |
| D — Confirmar inscrição | Formulário → "Campos obrigatórios válidos?" |
| E — ☰ Menu (só no celular) | Início → Menu aberto → (link Inscrição) → Formulário |

## Formulário → fluxo (cada campo é usado)

| Campo | Onde entra no fluxo |
|---|---|
| Nome completo * | comprovante e crachá |
| E-mail * | decisão "já está inscrito?", comprovante e lista de espera |
| Tipo de participante * | crachá (aluno, professor ou comunidade) |
| Curso ou turma | crachá e certificado |
| Atividades de interesse * | decisão "há vagas nas atividades escolhidas?" |

Decisões do fluxo: campos válidos? → e-mail já inscrito? → há vagas? Todo caminho termina num oval: já inscrito, lista de espera ou inscrição confirmada.
