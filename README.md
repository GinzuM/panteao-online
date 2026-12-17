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
- `peerjs.min.js` — biblioteca PeerJS 1.5.5 (MIT), usada na sinalização da conexão; licença em `LICENSE-peerjs.txt`.
- `README.md` — este arquivo.

Sem build, sem banco de dados e sem variáveis de ambiente.

## Conexão

- A troca automática dos dados de conexão (sinalização WebRTC) usa o serviço público do [PeerJS](https://peerjs.com/), com o código da sala como endereço de quem criou.
- A partida roda direto entre os aparelhos via WebRTC (`RTCDataChannel`), criptografada de ponta a ponta.
- Servidores STUN públicos (Google e Cloudflare) descobrem o endereço de internet de cada aparelho.
- Retransmissores TURN públicos (PeerJS e Open Relay / Metered) entram como caminho reserva quando a rede bloqueia a conexão direta (NAT simétrico/CGNAT). Para produção séria, troque por um TURN próprio.
- Fontes Cinzel/Alegreya Sans vêm do Google Fonts; sem internet, o jogo cai para fontes reserva.

Quem cria a sala é a autoridade da partida: valida as jogadas e envia a cada jogador só a sua visão — a mão do oponente nunca é enviada, só a quantidade de cartas.

## Deploy

Site estático: importe o repositório na Vercel com framework preset "Other", sem comando de build e output na raiz. HTTPS é necessário para a conexão entre aparelhos diferentes, e a Vercel já serve em HTTPS.

## Limitações conhecidas

- Qualquer pessoa com o código da sala pode entrar nela; compartilhe o código só com quem vai jogar.
- Algumas operadoras bloqueiam conexão direta nos dados móveis; o TURN cobre a maioria dos casos, mas se não fechar, tentem com um dos dois no Wi-Fi.
- Manter a página aberta durante a partida; trocar de app por muito tempo pode suspender a página no celular e derrubar a conexão.
