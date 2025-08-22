# 05 - Instruções Finais de Setup e Deploy

## Resumo dos Arquivos

Você agora tem 4 arquivos .md principais para construir o sistema completo:

1. **01-setup-inicial.md** - Configuração do ambiente e banco
2. **02-backend-api.md** - API Node.js + Express + PostgreSQL
3. **03-frontend-admin.md** - Painel React para administradores
4. **04-pwa-entregadores.md** - PWA para entregadores em campo

## Ordem de Implementação Recomendada

### Fase 1: Infraestrutura (Dia 1)
```bash
# 1. Seguir 01-setup-inicial.md
mkdir projeto-entrega-panfletos
cd projeto-entrega-panfletos
docker-compose up -d

# 2. Verificar banco
docker ps
```

### Fase 2: Backend (Dias 2-3)
```bash
# Seguir 02-backend-api.md
cd backend
npm install
npx prisma generate
npx prisma db push
npm run dev
```

### Fase 3: Frontend Admin (Dias 4-5)
```bash
# Seguir 03-frontend-admin.md
cd frontend-admin
npm install
npm run dev
```

### Fase 4: PWA (Dias 6-8)
```bash
# Seguir 04-pwa-entregadores.md
cd pwa-app
npm install
npm run dev
```

## Configurações Obrigatórias

### Google Maps API
1. Acesse [Google Cloud Console](https://console.cloud.google.com/)
2. Crie um projeto ou use existente
3. Ative as APIs:
   - Maps JavaScript API
   - Geocoding API (opcional)
4. Crie uma chave API
5. Configure restrições de domínio
6. Adicione a chave nos arquivos .env

### Usuário Admin Inicial
Execute no backend após setup:

```sql
-- Conectar ao PostgreSQL e executar:
INSERT INTO users (name, email, password, role) 
VALUES (
  'Admin', 
  'admin@entregapp.com', 
  '$2a$10$hash_da_senha_aqui', -- Use bcrypt para gerar
  'ADMIN'
);
```

Ou via Prisma Studio:
```bash
cd backend
npx prisma studio
```

## Estrutura Final do Projeto

```
projeto-entrega-panfletos/
├── backend/                    # API Node.js
│   ├── src/
│   ├── uploads/               # Arquivos KML e fotos
│   ├── prisma/
│   └── package.json
├── frontend-admin/            # Painel React
│   ├── src/
│   └── package.json
├── pwa-app/                   # PWA Entregadores
│   ├── src/
│   ├── public/
│   └── package.json
├── docker-compose.yml         # PostgreSQL + PostGIS
└── README.md
```

## Testes Essenciais

### Backend
```bash
# Testar endpoints principais
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@entregapp.com","password":"senha123"}'
```

### Frontend Admin
1. Login com usuário admin
2. Criar nova campanha
3. Upload de arquivo KML
4. Vincular entregador
5. Visualizar mapa

### PWA
1. Login com usuário entregador
2. Verificar carregamento da campanha
3. Testar captura de foto
4. Verificar GPS e mapa
5. Testar modo offline

## Deploy em Produção

### Opção 1: VPS Simples
```bash
# Backend
cd backend
npm run build
npm start

# Frontend Admin (build estático)
cd frontend-admin
npm run build
# Servir pasta dist/ com nginx

# PWA (build estático)
cd pwa-app
npm run build
# Servir pasta dist/ com nginx + HTTPS
```

### Opção 2: Docker Completo
```dockerfile
# Dockerfile.backend
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3001
CMD ["npm", "start"]
```

### Configuração Nginx
```nginx
# /etc/nginx/sites-available/entregapp
server {
    listen 443 ssl;
    server_name admin.entregapp.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        root /var/www/frontend-admin/dist;
        try_files $uri $uri/ /index.html;
    }
    
    location /api {
        proxy_pass http://localhost:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 443 ssl;
    server_name app.entregapp.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        root /var/www/pwa-app/dist;
        try_files $uri $uri/ /index.html;
        
        # PWA headers
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        add_header Service-Worker-Allowed "/";
    }
}
```

## Configurações de Produção

### Variáveis de Ambiente
```bash
# Backend (.env.production)
NODE_ENV=production
PORT=3001
DATABASE_URL="postgresql://user:pass@localhost:5432/entrega_panfletos"
JWT_SECRET="chave-super-segura-256-bits-minimo"
GOOGLE_MAPS_API_KEY="sua-chave-producao"
ALLOWED_ORIGINS="https://admin.entregapp.com,https://app.entregapp.com"

# Frontend Admin (.env.production)
REACT_APP_API_URL=https://admin.entregapp.com/api
REACT_APP_GOOGLE_MAPS_API_KEY=sua-chave-producao

# PWA (.env.production)
VITE_API_URL=https://admin.entregapp.com/api
VITE_GOOGLE_MAPS_API_KEY=sua-chave-producao
```

### Segurança
```bash
# Firewall básico
ufw allow 22    # SSH
ufw allow 80    # HTTP (redirect)
ufw allow 443   # HTTPS
ufw allow 5432  # PostgreSQL (apenas local)
ufw enable

# SSL com Let's Encrypt
certbot --nginx -d admin.entregapp.com -d app.entregapp.com
```

## Backup e Manutenção

### Backup Automático
```bash
#!/bin/bash
# backup.sh
DATE=$(date +%Y%m%d_%H%M%S)
pg_dump entrega_panfletos > /backups/db_$DATE.sql
tar -czf /backups/uploads_$DATE.tar.gz uploads/
```

### Monitoramento
```bash
# Logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
pm2 logs entregapp-backend
```

## Troubleshooting Comum

### Problema: "Geolocalização não funciona"
**Solução**: PWA deve rodar em HTTPS para GPS funcionar

### Problema: "Foto não carrega no mapa"
**Solução**: Verificar permissões da pasta uploads/ e configuração do nginx

### Problema: "KML não processa"
**Solução**: Validar formato XML e estrutura dos placemarks

### Problema: "Banco não conecta"
**Solução**: Verificar se PostgreSQL está rodando e URL de conexão

### Problema: "Mapa não carrega"
**Solução**: Verificar chave Google Maps API e quotas

## Funcionalidades Futuras (V2)

### Melhorias Possíveis
- [ ] Push notifications para entregadores
- [ ] Relatórios avançados com gráficos
- [ ] Integração com WhatsApp/SMS
- [ ] Rotas otimizadas (Google Directions)
- [ ] Dashboard em tempo real
- [ ] Multi-empresa (SaaS)
- [ ] App React Native

### Integrações
- [ ] Webhook para sistemas externos
- [ ] API para relatórios
- [ ] Exportação de dados (Excel/PDF)
- [ ] Integração com CRM

## Suporte e Documentação

### Para Desenvolvedores
- Código documentado inline
- API endpoints documentados
- Estrutura modular para facilitar manutenção
- Testes unitários (implementar futuramente)

### Para Usuários
- Manual do administrador
- Guia de uso do PWA
- Troubleshooting básico
- Vídeos tutoriais (opcional)

## Checklist Final

### ✅ Infraestrutura
- [ ] PostgreSQL + PostGIS rodando
- [ ] Docker configurado
- [ ] Backup automático configurado

### ✅ Backend
- [ ] API rodando na porta 3001
- [ ] Autenticação JWT funcionando
- [ ] Upload de KML funcionando
- [ ] Upload de fotos funcionando
- [ ] Banco de dados populado

### ✅ Frontend Admin
- [ ] Login funcionando
- [ ] Criação de campanhas
- [ ] Upload de KML
- [ ] Visualização de mapas
- [ ] Gestão de entregadores

### ✅ PWA
- [ ] Login de entregador
- [ ] Carregamento de campanha
- [ ] GPS funcionando
- [ ] Câmera funcionando
- [ ] Modo offline funcionando
- [ ] Sincronização automática
- [ ] Instalação PWA

### ✅ Produção
- [ ] HTTPS configurado
- [ ] Domínios configurados
- [ ] SSL certificates válidos
- [ ] Nginx configurado
- [ ] Monitoramento ativo
- [ ] Backup funcionando

## Contatos e Recursos

### Links Úteis
- [Google Maps API Documentation](https://developers.google.com/maps/documentation)
- [PWA Best Practices](https://web.dev/progressive-web-apps/)
- [PostgreSQL + PostGIS Guide](https://postgis.net/workshops/postgis-intro/)
- [React PWA Guide](https://create-react-app.dev/docs/making-a-progressive-web-app/)

### Comandos de Referência Rápida
```bash
# Reiniciar todos os serviços
docker-compose restart
pm2 restart entregapp-backend
systemctl reload nginx

# Ver logs
docker logs entregapp_db
pm2 logs entregapp-backend
tail -f /var/log/nginx/error.log

# Backup manual
pg_dump entrega_panfletos > backup_$(date +%Y%m%d).sql
tar -czf uploads_backup.tar.gz uploads/

# Verificar status
systemctl status nginx
pm2 status
docker ps
```

---

**🎉 Parabéns!** Você agora tem todas as instruções necessárias para construir um sistema completo de relatórios de entrega de panfletos com PWA, geolocalização e processamento de KML.

**Próximos passos:**
1. Siga os arquivos .md na ordem (01 → 02 → 03 → 04)
2. Teste cada módulo antes de passar para o próximo
3. Configure produção com HTTPS
4. Implemente melhorias conforme necessário

**Boa sorte com o desenvolvimento! 🚀**