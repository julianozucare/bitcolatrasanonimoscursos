# 🚀 Guia de Deploy em Produção — GitHub Pages
**Projeto:** Plataforma LMS *"Bitcólatras Anônimos"*  
**Slogan:** *"te ajudando a se manter no vício do Bitcoin"*  
**Destinatário:** Juliano  

Este manual traz o passo a passo exato para publicar a plataforma gratuitamente no **GitHub Pages**, garantindo compatibilidade total com servidores Linux (HTTPS, zero espaços e zero acentos nas rotas de arquivos).

---

## 📁 A) Estrutura de Pastas Final Exigida

Antes de subir os arquivos para o GitHub, confirme que a raiz do projeto possui exatamente esta estrutura limpa (Web Safe):

```text
auto-custodia/  (ou pasta raiz do seu repositório)
├── index.html
├── assets/
│   └── logo-bitcolatras.png
└── instrucoes_github_pages/
    └── GUIA_DE_DEPLOY.md
```

> **Atenção:**
> - O arquivo principal **precisa** se chamar exatamente `index.html` (tudo minúsculo) na raiz do repositório.
> - A pasta de imagens agora se chama `assets` e o arquivo da logo é `logo-bitcolatras.png` (sem espaços e sem acento no `ó`), já atualizado no código do `index.html`.
> - Opcional: caso não queira publicar a pasta `cursos/` (texto bruto) ou `instrucoes_github_pages/` no site público, você pode movê-las para fora da pasta do repositório antes do `git add .` ou listá-las em um arquivo `.gitignore`.

---

## 💻 B) Comandos de Terminal (Git & Push para o GitHub)

### Passo 1 — Crie um repositório vazio no GitHub
1. Acesse [https://github.com/new](https://github.com/new).
2. Escolha um nome para o repositório (exemplo: `bitcolatras-anonimos` — sem espaços nem acentos).
3. Deixe a visibilidade como **Public** (necessário para GitHub Pages gratuito em contas padrão).
4. **Não** marque *Add a README*, *.gitignore* ou *License* (deixe o repositório 100% vazio).
5. Clique em **Create repository** e copie a URL do repositório exibida na tela (ex.: `https://github.com/SEU_USUARIO/bitcolatras-anonimos.git`).

### Passo 2 — Inicialize, comite e envie os arquivos via Terminal (macOS)
Abra o aplicativo **Terminal** no Mac e execute os comandos abaixo, um por vez:

```bash
# 1. Entre na pasta do projeto
cd "/Users/imac27pol./Desktop/auto custódia"

# 2. Inicialize o repositório Git local
git init

# 3. Adicione todos os arquivos preparados para publicação
git add .

# 4. Crie o primeiro commit de produção
git commit -m "Deploy inicial: Plataforma LMS Bitcólatras Anônimos"

# 5. Garanta que o branch principal se chame 'main'
git branch -M main

# 6. Conecte sua pasta local ao repositório criado no GitHub
# (SUBSTITUA a URL abaixo pela URL real do seu repositório!)
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git

# 7. Envie os arquivos para o GitHub
git push -u origin main
```

> **Dica de Segurança (macOS):** Na primeira vez que rodar `git push`, o GitHub pode pedir login via navegador ou **Personal Access Token (PAT)** em vez da senha comum da conta. Se preferir, você também pode usar o aplicativo oficial **GitHub Desktop** apontando para essa mesma pasta.

---

## 🌐 C) Ativando a Hospedagem Gratuita no Site do GitHub

Assim que o comando `git push -u origin main` concluir sem erros, siga exatamente este caminho no site do GitHub:

1. Abra a página do seu repositório no GitHub.
2. No menu superior do repositório, clique em **Settings** (Configurações ⚙️).
3. Na barra lateral esquerda, procure a seção **Code and automation** e clique em **Pages**.
4. Em **Build and deployment**:
   - Em **Source**, selecione **Deploy from a branch**.
   - Em **Branch**, selecione **main** e a pasta **/ (root)**.
5. Clique no botão **Save**.
6. Aguarde de **1 a 3 minutos** e atualize a página (F5). Um card verde aparecerá no topo de **Pages** exibindo o link oficial no ar:
   ```text
   https://SEU_USUARIO.github.io/SEU_REPOSITORIO/
   ```

---

## ✅ Checklist Pós-Deploy (Teste Rápido em Produção)

Após abrir o link público no navegador:
- [ ] A logo `assets/logo-bitcolatras.png` aparece nítida no cabeçalho e faz o efeito glitch neon ao passar o mouse.
- [ ] O botão **Acesso Admin** abre o modal e autentica com as credenciais administrativas, exibindo a Dashboard do Administrador.
- [ ] Criar uma Chave de Acesso, cadastrar um aluno teste e aprová-lo funciona perfeitamente com a tela de celebração **"ACESSO LIBERADO! Bem-vindo à plataforma."**.
- [ ] Ao abrir o DevTools (F12 → Application → Local Storage), os registros em `bitcolatras_users`, `bitcolatras_session` e `bitcolatras_keys` aparecem cifrados (`enc_v1:...`), sem dados em texto claro.

### Como publicar atualizações futuras
Sempre que você editar o `index.html` ou adicionar novos arquivos localmente, basta rodar no Terminal:

```bash
cd "/Users/imac27pol./Desktop/auto custódia"
git add .
git commit -m "Atualização da plataforma"
git push
```

Em cerca de 1 minuto o GitHub Pages atualizará o site automaticamente. 🚀
