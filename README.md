# Panteão Online

Jogo de cartas de mitologia grega 1 vs 1 online, criado pelo amigo do Ginzu com o Muse dele (Newt) e hospedado aqui para os dois jogarem.

São 49 cartas (35 personagens, 8 comandos e 6 cenários). Cada jogador vê só a própria mão, e quem cria a sala joga primeiro.

## Como jogar

1. Um jogador abre o site, toca em **Criar sala** e recebe um código hexadecimal de 6 dígitos.
2. Ele manda o código (ou o link da sala) para o amigo.
3. O amigo digita o código, toca em **Entrar na sala** e o duelo começa — sem código de resposta.

A sala fica aberta enquanto quem criou mantiver a página aberta. Se a conexão cair no meio da partida, os dois reconectam com o mesmo código, sem perder o duelo. Tem desistência e revanche na mesma sala, trocando quem começa.

## Como rodar localmente

Não precisa instalar nada. Sirva a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

Prefira servidor local ou HTTPS; abrir o `index.html` direto do disco (`file://`) pode bloquear a conexão entre aparelhos em alguns navegadores.

## Estrutura

- `index.html` — arquivo único com HTML, CSS, JavaScript, dados das cartas, regras, textos e artes embutidas.
- `paho-mqtt-min.js` — cliente MQTT Eclipse Paho 1.1.0 (EPL-1.0), usado no transporte das mensagens; licença em `LICENSE-paho.txt`.
- `README.md` — este arquivo.

Sem build, sem banco de dados e sem variáveis de ambiente.

## Conexão

- As mensagens da partida passam por um retransmissor público MQTT sobre WebSocket seguro (wss), com o código da sala como endereço dos tópicos. Isso atravessa NAT, CGNAT e firewall de rede móvel, onde a conexão direta entre celulares (WebRTC) costumava falhar.
- Brokers públicos tentados em ordem: IoT Bhai (porta 443), EMQX, HiveMQ, ConnectMQ e Mosquitto. Se um estiver fora do ar, o jogo tenta o próximo automaticamente.
- Fontes Cinzel/Alegreya Sans vêm do Google Fonts; sem internet, o jogo cai para fontes reserva.

Quem cria a sala é a autoridade da partida: valida as jogadas e envia a cada jogador só a sua visão — a mão do oponente nunca é enviada, só a quantidade de cartas.

## Deploy

Site estático: importe o repositório na Vercel com framework preset "Other", sem comando de build e output na raiz. HTTPS é necessário para a conexão entre aparelhos diferentes, e a Vercel já serve em HTTPS.

## Limitações conhecidas

- Qualquer pessoa com o código da sala pode entrar nela; compartilhe o código só com quem vai jogar.
- A partida depende de um broker MQTT público gratuito; se todos caírem ao mesmo tempo, a sala não conecta até um deles voltar.
- Manter a página aberta durante a partida; trocar de app por muito tempo pode suspender a página no celular e derrubar a conexão.
