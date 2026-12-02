# Fase 3: Kamailio como proxy SIP na frente do FreePBX e do Asterisk

Laboratório VoIP/SIP em VMs (VirtualBox, rede Bridge). O Kamailio fica entre o
softphone e os PBXs: roteia por prefixo, balanceia com dispatcher e faz failover.

## Topologia

| Máquina | IP | Função |
|---|---|---|
| Softphone (MicroSIP) | 192.168.1.7 | Cliente, ramal 1001 |
| Kamailio 5.6.3 (Debian 12) | 192.168.1.12 | Proxy SIP (só sinalização) |
| FreePBX 17 (Asterisk 22) | 192.168.1.17 | PBX, exige autenticação (401) |
| Asterisk 20 (Fase 1) | 192.168.1.14 | PBX, aceita o Kamailio por IP |

```
MicroSIP (.7) --> Kamailio (.12) --+--> FreePBX  (.17)   prefixo 1xx
                                   +--> dispatcher set 1: .14 e .17   prefixo 2xxx
```

O áudio (RTP) não passa pelo Kamailio: ele só cuida da sinalização.

## O que foi feito

1. Proxy transparente: REGISTER e chamadas passam pelo Kamailio até o FreePBX.
   `record_route()` / `loose_route()` mantêm o proxy no caminho do diálogo.
2. Roteamento por prefixo (`$rU =~ "^2"`): números 2xxx vão para o dispatcher;
   o resto vai para o FreePBX.
3. Dispatcher (set 1, algoritmo 0 = hash do Call-ID) com OPTIONS a cada 10 s.
4. Failover: o timeout (`fr_timer` 3 s, resposta 408) marca o destino como
   inativo e tenta o próximo. O destino volta sozinho quando responde ao OPTIONS.

## Decisões e lições

- **Hash em vez de round-robin (alg 4):** o FreePBX responde 401 e o cliente reenvia o
  INVITE com outro branch; no round-robin o reenvio caía em outro destino e quebrava
  a autenticação. Com hash do Call-ID, os dois INVITEs vão ao mesmo destino.
- **`modparam("dispatcher", "flags", 2)`** é necessário para o failover
  (`ds_next_dst`) ter a lista de destinos.
- **fail2ban do FreePBX baniu o Kamailio:** o proxy mandava INVITEs que recebiam 401;
  o jail `asterisk-iptables` baniu o IP `.12` e as chamadas viraram 408 (mudas).
  Diagnóstico: `fail2ban.log` (Found, Ban) e iptables. Solução: `unbanip` e
  whitelist permanente em `freepbx/fail2ban-whitelist.local`.
- Asterisk 20 aceita o Kamailio por `identify` de IP, sem senha. O FreePBX exige digest.

## Como testar

- `sngrep -d enp0s3` no Kamailio para ver o fluxo SIP.
- `journalctl -u kamailio | grep LAB` mostra o destino de cada chamada e os failovers.
- Ligar para 2000 (eco no Asterisk ou IVR no FreePBX) e para 100 (IVR do FreePBX).
- Failover: desligar um destino, ligar para 2000 e ver `falha em ..., tentando o proximo destino`.

## Pendências conhecidas

- Chamadas para um ramal registrado via Kamailio entram em loop: o FreePBX grava o
  contato com o IP do Kamailio e devolve a chamada a ele. Falta registrar/usrloc
  (ou Path) no Kamailio.
- Terceiro destino no dispatcher e melhoria no áudio do IVR de teste.

## Arquivos

- `kamailio/kamailio.cfg`: configuração final.
- `kamailio/dispatcher.list`: destinos do dispatcher.
- `asterisk-fase1/`: trechos adicionados ao pjsip.conf e ao extensions.conf do Asterisk 20.
- `freepbx/fail2ban-whitelist.local`: whitelist do Kamailio no fail2ban.

Senhas e credenciais do laboratório não estão neste repositório.
