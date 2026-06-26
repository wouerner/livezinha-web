# Livezinha Frontend (SPA) 🎨

Este é o frontend da plataforma **Livezinha**, uma Single Page Application (SPA) desenvolvida com **Vue 3** e empacotada/servida usando o **Vite**.

A aplicação foi desenhada com foco em simplicidade e performance, sem dependências de roteamento complexo ou bibliotecas pesadas de estado, entregando uma interface fluida tanto para espectadores quanto para administradores e overlays de transmissão.

---

## 🛠️ Requisitos de Sistema

- **Node.js** (versão 18 ou superior)
- **npm** (gerenciador de pacotes padrão)

---

## 🚀 Configuração e Instalação

1. Vá para o diretório do frontend:
   ```bash
   cd frontend
   ```

2. Copie o arquivo de variáveis de ambiente:
   ```bash
   cp .env.example .env
   ```

3. Instale as dependências da aplicação:
   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento local do Vite:
   ```bash
   npm run dev
   ```
   A aplicação será iniciada por padrão na porta **5173** (`http://localhost:5173`).

5. Para gerar a versão de produção (compilada e otimizada):
   ```bash
   npm run build
   ```

6. Para visualizar a versão de produção gerada localmente:
   ```bash
   npm run preview
   ```

---

## 📐 Arquitetura do Frontend

A aplicação segue uma abordagem minimalista de arquitetura para facilitar a manutenção e manter o pacote extremamente leve:

- **Single Component Router**: A navegação é baseada no hash da URL (hash-routing) diretamente dentro do [App.vue](./src/App.vue), mapeando as seguintes rotas:
  - `#/public` — Interface pública do espectador.
  - `#/admin` — Painel administrativo do streamer.
  - `#/obs` — Visualização limpa e otimizada para overlay do OBS.
- **Zero Heavy Libraries**: Não são utilizados pacotes como *Vue Router*, *Pinia/Vuex* ou *Axios*. Todo o controle de estado é reativo no Vue e as chamadas de API usam a API nativa `fetch()`.
- **Base URL da API**: Por padrão, o frontend consome a API do backend local em `http://localhost/api`.
- **Health Check**: A aplicação monitora a saúde da conexão realizando uma requisição do tipo *polling* para o endpoint `/ping` a cada 10 segundos.
- **OBS Polling**: A tela de overlay (`#/obs`) realiza um *polling* HTTP contínuo a cada 2 segundos no endpoint `/lives/active/question` para identificar a pergunta ativa e exibi-la imediatamente na tela da transmissão.

---

## 💻 Telas da Aplicação

### 1. Área Pública do Espectador (`#/public`)
- Exibe o status da live ativa e informações do streamer.
- Permite enviar perguntas fornecendo o nome, handle do TikTok (opcional) e texto.
- Ao enviar, o espectador recebe uma senha de segurança em formato substantivo-adjetivo (ex: `gato-azul`). Com ela, o usuário pode editar ou apagar sua própria pergunta sem precisar criar contas de acesso.
- Permite votar nas perguntas públicas de outros espectadores para colocá-las em destaque.

### 2. Painel do Administrador (`#/admin`)
- Tela de login de administrador.
- **Gerenciamento de Lives**: Criação, edição, agendamento e exclusão de transmissões.
- **Moderação de Perguntas**: Listagem detalhada de todas as perguntas enviadas pelos usuários. O administrador pode aceitar, destacar, marcar como respondida, alterar status ou excluí-las.
- **Notas Rápidas**: Bloco de notas integrado para o streamer gerenciar tópicos ou lembretes rápidos durante a live.

### 3. Overlay OBS (`#/obs`)
- Visualização com fundo transparente projetada especificamente para ser adicionada como uma **Browser Source** (Fonte de Navegador) no OBS Studio.
- Mostra dinamicamente a pergunta que o administrador marcou como "Ativa" no painel, com transições suaves.

---

## 💡 Dicas de Desenvolvimento

- **Extensão Recomendada**: Para desenvolvimento no VS Code, utilize a extensão oficial **Vue - Volar** (`Vue.volar`) para suporte de sintaxe e autocompletar.
