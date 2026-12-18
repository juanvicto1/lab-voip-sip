# Fase 4 — Discador preditivo com VICIdial

Parte do laboratório VoIP/SIP: aqui eu montei, do zero, o equivalente open-source de um discador de campanhas (o mesmo tipo de sistema que opero no trabalho), integrado ao FreePBX da Fase 2.

## Resultado

Primeiro ciclo completo de discagem preditiva (modo RATIO) dentro do laboratório:

```
VICIdial (192.168.1.10) -> carrier FREEPBXLAB -> FreePBX (192.168.1.17) -> ramal 1001 atende
                                   |
                  VICIdial une o cliente (1001) ao agente (agente1) na conferência
```

Nada sai da rede local: o carrier aponta só para o FreePBX.

## O que foi montado

- ViciBox 12 (OpenSUSE, Asterisk 18, VICIdial 2.14) em uma VM, IP fixo
- Campanha LABTEST: Dial Method RATIO, Auto Dial Level 1, Local Call Time 24hours
- Lista com leads de teste (números próprios e fictícios); leads de exemplo do ViciBox marcados como DNC
- Carrier FREEPBXLAB: tronco SIP por IP, sem registro, prefixo de discagem 9
- FreePBX: tronco PJSIP "ViciDial" (autenticação por IP, permit só do IP do VICIdial) e rota de entrada para o ramal 1001
- Usuário e telefone do agente (ramal SIP registrado no ViciBox)

## Configuração do carrier (sem credenciais)

```
[FREEPBXLAB]
type=friend
host=192.168.1.17
port=5060
dtmfmode=rfc2833
disallow=all
allow=ulaw
allow=alaw
qualify=yes
insecure=port,invite
canreinvite=no
context=trunkinbound
```

Dialplan do carrier:

```
exten => _9X.,1,AGI(agi://127.0.0.1:4577/call_log)
exten => _9X.,n,Dial(SIP/FREEPBXLAB/${EXTEN:1},,tTo)
exten => _9X.,n,Hangup
```

## O que aprendi

- O agente do VICIdial é uma chamada que fica aberta numa sala de conferência; se ela cai, a sessão morre e é preciso fazer logout e login de novo.
- A senha do telefone do agente precisa ser igual nos dois cadastros (usuário e telefone).
- Em RATIO o VICIdial só entrega a ligação ao agente depois que o cliente atende.
- As permissões do admin são checadas página por página (por exemplo, Modify Carriers).
- Erros reais diagnosticados: telefone não criado por falta de Voicemail Box, sessão do agente perdida, IP da VM que mudou por DHCP.

## Próximos passos

- AMD (detecção de secretária eletrônica) e ajuste da razão de discagem
- Carrier real (Telnyx) com avisos prévios
- Fase 5: Homer (captura e análise do tráfego SIP)

Senhas e dados sensíveis ficaram fora do repositório.
