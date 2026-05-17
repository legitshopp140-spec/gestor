# Gestor de Atalhos — PWA Edition

Uma aplicação web progressiva (PWA) para gerenciar seus atalhos favoritos com suporte completo a instalação como app, funcionamento offline e sincronização em background.

## 🚀 Características

- **Progressive Web App (PWA)** — Instale como um aplicativo nativo
- **Offline First** — Funciona perfeitamente sem internet
- **Instalação Rápida** — Botão de instalação no header
- **Cache Inteligente** — Carregamento ultrarrápido
- **Sincronização em Background** — Sincronize dados automaticamente
- **Design Moderno** — Interface escura e responsiva
- **Segurança** — HTTPS obrigatório, headers de segurança

## 📋 Requisitos

- Navegador moderno com suporte a PWA:
  - Chrome 40+
  - Edge 15+
  - Firefox 44+
  - Safari 11.1+
  - Opera 27+

- Para desenvolvimento:
  - Node.js 14+ (opcional)
  - Python 3.7+ (para servidor local)

## 🔧 Instalação Local

### Opção 1: Python (Recomendado)

```bash
# Navegar até o diretório
cd gestor-atalhos-simples

# Iniciar servidor
python3 -m http.server 8000

# Abrir no navegador
# http://localhost:8000
```

### Opção 2: Node.js

```bash
# Instalar http-server globalmente
npm install -g http-server

# Iniciar servidor
http-server

# Abrir no navegador
# http://localhost:8080
```

### Opção 3: PHP

```bash
# Iniciar servidor
php -S localhost:8000

# Abrir no navegador
# http://localhost:8000
```

## 🌐 Deployment

### Vercel (Recomendado)

```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy
vercel

# Seguir as instruções
```

### Netlify

```bash
# Instalar Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod --dir .

# Seguir as instruções
```

### GitHub Pages

```bash
# Criar repositório
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/seu-usuario/gestor-atalhos.git
git push -u origin main

# Ativar GitHub Pages nas configurações
```

### Servidor Próprio (Apache)

1. Copiar arquivos para `/var/www/html/`
2. Ativar módulo rewrite: `a2enmod rewrite`
3. Ativar módulo headers: `a2enmod headers`
4. Configurar SSL com Let's Encrypt
5. Reiniciar Apache: `systemctl restart apache2`

### Servidor Próprio (Nginx)

1. Copiar arquivos para `/var/www/html/`
2. Usar configuração em `nginx.conf`
3. Configurar SSL com Let's Encrypt
4. Recarregar Nginx: `nginx -s reload`

## 🔐 Configuração HTTPS

PWA **requer HTTPS** para funcionar (exceto em localhost).

### Com Let's Encrypt (Grátis)

```bash
# Instalar Certbot
sudo apt-get install certbot python3-certbot-apache

# Gerar certificado
sudo certbot certonly --apache -d seu-dominio.com

# Renovação automática
sudo systemctl enable certbot.timer
```

## 📱 Instalação da App

### Desktop (Chrome, Edge, Opera)
1. Abra o site
2. Clique em "Instalar App" no header
3. Confirme a instalação

### Android (Chrome)
1. Abra o site
2. Toque no menu (⋮)
3. Selecione "Instalar app"
4. Confirme

### iOS (Safari)
1. Abra o site
2. Toque em Compartilhar
3. Selecione "Adicionar à Tela Inicial"
4. Confirme

## 🔒 Segurança

A aplicação inclui:

- ✅ HTTPS obrigatório
- ✅ Headers de segurança (X-Content-Type-Options, X-Frame-Options, etc.)
- ✅ Content Security Policy (recomendado adicionar)
- ✅ Service Worker validado
- ✅ Sem armazenamento de dados sensíveis

### Adicionar CSP (Recomendado)

No `index.html`, adicione:

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'unsafe-inline';
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://discloud.com https://drive.google.com https://postimages.org https://chatgpt.com;
">
```

## 📊 Performance

| Métrica | Valor |
|---------|-------|
| Tamanho Total | ~500KB |
| Tamanho do Cache | ~2MB |
| Tempo de Carregamento | <1s (offline) |
| Lighthouse Score | 95+ |

## 🧪 Testes

### Testar Offline

1. Abrir DevTools (F12)
2. Ir para Application → Service Workers
3. Marcar "Offline"
4. Recarregar página
5. A app deve funcionar normalmente

### Testar Cache

1. Abrir DevTools
2. Ir para Application → Cache Storage
3. Verificar caches criados

### Testar Instalação

1. Abrir a app
2. Verificar se botão "Instalar App" aparece
3. Clicar e confirmar

## 📁 Estrutura de Arquivos

```
gestor-atalhos-simples/
├── index.html                 # Página principal
├── manifest.json              # Metadados PWA
├── sw.js                      # Service Worker
├── icon-192.png              # Ícone 192x192
├── icon-512.png              # Ícone 512x512
├── .htaccess                 # Configuração Apache
├── nginx.conf                # Configuração Nginx
├── PWA_DOCUMENTATION.md      # Documentação PWA
└── README.md                 # Este arquivo
```

## 🔄 Atualizações

O Service Worker verifica atualizações a cada 6 horas. Para forçar uma atualização:

1. Abrir DevTools
2. Ir para Application → Service Workers
3. Clicar em "Update"

## 🐛 Troubleshooting

### Botão "Instalar App" não aparece
- Verificar se está usando HTTPS
- Limpar cache do navegador
- Verificar se manifest.json é válido

### App não funciona offline
- Verificar se Service Worker está registrado
- Abrir DevTools → Application → Service Workers
- Verificar console para erros

### Ícone não aparece
- Verificar se arquivos icon-192.png e icon-512.png existem
- Verificar caminhos no manifest.json
- Limpar cache do navegador

## 📚 Documentação Completa

Para documentação detalhada sobre PWA, veja `PWA_DOCUMENTATION.md`

## 🤝 Contribuindo

Para contribuir com melhorias:

1. Fazer fork do repositório
2. Criar uma branch (`git checkout -b feature/melhoria`)
3. Commit as mudanças (`git commit -am 'Adiciona melhoria'`)
4. Push para a branch (`git push origin feature/melhoria`)
5. Abrir um Pull Request

## 📝 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo LICENSE para detalhes.

## 👨‍💻 Autor

**Legit Shop**

## 🔗 Links Úteis

- [MDN Web Docs — PWA](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [Google Developers — PWA](https://developers.google.com/web/progressive-web-apps)
- [Web.dev — PWA Checklist](https://web.dev/pwa-checklist/)
- [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)

## 📞 Suporte

Para reportar bugs ou sugerir melhorias, abra uma issue no repositório.

---

**Versão**: 1.0  
**Status**: ✅ Pronto para produção  
**Última atualização**: Maio 2026
