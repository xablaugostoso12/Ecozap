# EcoZap 🟣

> Mensageiro instantâneo **Peer-to-Peer (P2P)** leve, focado em armazenamento local, comunicação direta via **PeerJS** e experiência mobile-first sem dependência de backend central para troca de mensagens.

---

## Sobre o Projeto

O **EcoZap** é uma aplicação web/mobile desenvolvida em HTML5, CSS3 e JavaScript puro com persistência local em `localStorage` e `IndexedDB`. A comunicação de dados e mídia ocorre diretamente entre os peers conectados via WebRTC/PeerJS, permitindo trocas rápidas de mensagens, áudios, arquivos, figurinhas personalizadas e chamadas.

### Principais Recursos Atuais
- **Autenticação e Perfil Local:** criação de conta com validação de `@gmail.com`, `@` único, recado/status, foto de perfil e aceite de Termos de Uso.
- **Conexão P2P e Solicitações:** fluxo de solicitações de contato (enviadas/recebidas), reconexão automática com *heartbeat* e fila de envios pendentes (`pendingOutbox`).
- **Mensagens e Interações:** envio de texto com detecção de links, respostas/citações, edição de mensagens, reações rápidas, busca na conversa, modo fantasma e mensagens autodestrutivas.
- **Mídia, Áudio e Arquivos:** gravação de áudio no chat (até 20 minutos com pausar e retomar), envio de fotos/vídeos com compressão configurável e transferência chunked de arquivos até **1 GB** via `IndexedDB`.
- **Figurinhas e GIFs com Áudio:** estúdio local para criar figurinhas e GIFs anexando áudio gravado ou arquivo de som, além de baixar ou salvar figurinhas da conversa.
- **Chamadas de Voz e Vídeo:** chamadas via `Peer.call` com controle de microfone, câmera, reforço de viva-voz, tela cheia e suporte a *Picture-in-Picture* (PiP).
- **Temas e Personalização:** alternância entre tema claro e tema preto total, além de papel de parede customizado para as conversas.

---

## Mega Atualização (Grupos e Enquetes)

Planejamento da próxima grande versão do **EcoZap**:

- **Gestão de Grupos:**
  - Edição de **nome** e **foto** do grupo após a criação.
  - Limite de até **50 membros** por grupo.
  - Ações de **expulsar membro** e **selecionar/remover administrador (`adm`)**.
  - Exibição do **nome do remetente acima da mensagem** exclusivamente em conversas em grupo.
- **Enquetes em Grupo (Dono e Administradores):**
  - Criação restrita ao **dono** ou **administradores (`adm`)**.
  - De **2 a 5 opções** de resposta (com adição dinâmica de opções até o limite de 5).
  - Configuração de **voto único** ou **múltiplas respostas**.
  - Duração/expiração em **5 horas**, **24 horas**, **3 dias** ou **7 dias** (máximo de 7 dias).
  - Exibição automática do **vencedor** ao encerrar o prazo, mantendo o fluxo normal das demais mensagens na conversa.

---

## Tecnologias Utilizadas
- **HTML5 & CSS3** (variáveis CSS, temas claro/escuro, layout responsivo mobile-first)
- **JavaScript (ES6+)**
- **PeerJS** (`peerjs@1.5.4`) para sinalização e canais de dados/mídia P2P
- **WebRTC (`getUserMedia` / `MediaRecorder` / `AudioContext`)** para áudio, vídeo e chamadas
- **IndexedDB & localStorage** para persistência local e cache de arquivos

