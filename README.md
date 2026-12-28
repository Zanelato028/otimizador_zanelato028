# Zanelato Optimize

Painel honesto de otimizacao para Windows, em portugues, feito pelo Davi (Zanelato).

Numeros reais, antes e depois, tudo reversivel com backup. **Sem promessa magica de FPS** — se a memoria ja esta livre, ele diz que o ganho e zero.

## O que tem dentro

- **Memoria RAM** — uso total/livre, quem mais usa RAM, limpar memoria standby, fechar programa (Discord, Steam, Medal, ModFy, ETS2, CS e sistema sao protegidos)
- **Limpeza de discos** — temporarios, lixeira so medida (esvaziar so com confirmacao), Flush DNS
- **Desempenho** — score de saude, OTIMIZAR TUDO com antes/depois, ponto de restauracao e otimizacoes do Windows reversiveis com backup
- **Energia** — planos de energia, CPU minima/maxima, tela/suspensao, USB, hibernacao
- **Inicializacao** — apps que abrem com o Windows, desativar/reativar com backup
- **Windows Bonito PRO** (pago) — temas visuais reversiveis desbloqueados por chave

## Como usar

Baixe o `ZanelatoOptimize.exe`, clique e abra (pede administrador, sem janela de CMD).
Se o Windows avisar que protegeu seu PC por o app nao ser assinado: **Mais informacoes -> Executar assim mesmo**.

## Atualizacao automatica

O painel checa sozinho se saiu versao nova (botao **Verificar atualizacao** na barra lateral).
Quando tiver, ele avisa, baixa, confere o arquivo (SHA256), se troca no mesmo lugar
(com backup `.old`) e reabre atualizado. Ninguem precisa baixar na mao de novo.

Este repositorio guarda o `version.json` e o executavel (em base64, `ZanelatoOptimize.exe.b64`)
que o atualizador consulta.
