# ANP • Polícia Federal

Sistema da **Academia Nacional de Polícia** da Polícia Federal no **Nova Capital Roleplay**, servidor de GTA San Andreas. Cuida da formação inteira: inscrição, pagamento, aulas, presença, provas, resultados e formatura.

> Projeto fictício de roleplay, sem vínculo com órgãos públicos.

## O que tem aqui

| Pasta | Conteúdo | Versão |
|---|---|---|
| `portal/` | Portal da Academia (Cloudflare Workers, D1 e R2) | R346 |
| `portal/testes/` | Testes automáticos do Portal | R346 |
| `bot/` | Bot do Discord (Node.js e discord.js) | 1.0.506 |
| `central-antiga/` | Central de Correção em Google Apps Script, desativada | Arquivo |

## Portal
- Cadastro e entrada pelo Discord ou por usuário e senha, com autenticador em duas etapas.
- Área do Candidato: ficha, cronograma, notas, presença, materiais e avaliações.
- Provas no próprio site, com cronômetro, correção automática das questões de marcar e apoio de IA nas escritas. A nota só vale depois da aprovação da Direção.
- Gestão: candidatos, alunos, equipe, contas, concursos, frequência, avaliações, publicações e auditoria.
- Transcrição dos atendimentos do Discord.

## Bot
- Inscrições, pagamentos do jogo e análise de comprovantes.
- Atendimento por tickets, com registro no Portal.
- Turnos, presença, aulas, resultados e promoções de cargo.
- Comunicados, materiais, advertências, desligamentos e proteção do servidor.

## Como rodar o Bot
```bash
cd bot
npm ci
cp .env.exemplo .env
npm start
```
Precisa do Node.js 22.13 ou mais novo. Preencha o `.env` antes de iniciar. Na Discloud, envie o conteúdo da pasta `bot/`; o `discloud.config` já está pronto.

Testes do Bot:
```bash
npm test
```

## Como publicar o Portal
O Portal é um arquivo só, `portal/worker.mjs`. Os nomes das configurações estão em `portal/CONFIGURACAO.md`.

## Segurança
- Nenhuma senha, chave ou token está neste repositório.
- O `.env`, os dados dos candidatos e os arquivos das provas ficam de fora. **Nunca envie esses arquivos.**
- Mantenha o repositório **privado**: o código mostra as regras de correção e os identificadores do servidor.

## Direitos
Uso restrito à equipe da Academia. Todos os direitos reservados.
