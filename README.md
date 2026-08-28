# lab-voip-sip
Laboratório pessoal de VoIP/SIP — construindo do zero uma arquitetura equivalente à que opero profissionalmente, usando ferramentas open-source


Laboratório VoIP/SIP

Laboratório pessoal de estudo, construindo do zero uma arquitetura de 
telefonia IP equivalente à que utilizo profissionalmente, só que com 
ferramentas open-source, para entender cada camada por dentro.

Stack
- Debian 13 (VM local)
- Asterisk 20 (compilado do código-fonte)
- PJSIP (transporte SIP)
- sngrep + Wireshark (análise de tráfego)



Fase 1 - Fundamentos de SIP puro 

Objetivo: entender o protocolo SIP na prática, sem interface gráfica escondendo a configuração.

O que foi feito
- Compilação do Asterisk 20 a partir do código-fonte, no Debian 13
- Configuração manual de dois ramais SIP (PJSIP), incluindo endpoint, 
  autenticação e AOR, direto nos arquivos `.conf`
- Registro de dois softphones (Zoiper) e primeira ligação VoIP completa 
  entre os ramais
- Captura e análise da chamada com `sngrep`, identificando o fluxo 
  completo: INVITE → 401 Unauthorized → INVITE autenticado → 100 Trying 
  → 180 Ringing → 200 OK → ACK → BYE
- Identificação do SDP (Session Description Protocol) dentro do INVITE, 
  onde codec de áudio e porta RTP são negociados

Troubleshooting real
Durante a configuração, o registro dos ramais falhou duas vezes, com 
diagnóstico feito lendo os logs do PJSIP em tempo real:

1. Erro 408 (Request Timeout): o Asterisk não tinha nenhum transporte 
   SIP configurado - resolvido adicionando o bloco `[transport-udp]`.
2. Erro 401 (Unauthorized) senha divergente entre o arquivo de 
   configuração e o softphone - corrigido conferindo as credenciais.
3. Erro 404 (Not Found): o nome do bloco AOR não coincidia com o nome 
   do endpoint (`[1001-aor]` em vez de `[1001]`), impedindo o Asterisk de 
   associar o registro - corrigido renomeando os blocos AOR para bater 
   com o nome do endpoint.

Esse processo de diagnóstico, capturar o erro, ler o log da camada SIP, 
isolar a causa raiz e corrigir a configuração, é o mesmo tipo de 
troubleshooting que faço no ambiente de produção da empresa onde trabalho, 
só que aqui pude ver a causa desde a origem do protocolo.
