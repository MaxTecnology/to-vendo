# 01 - Setup Inicial do Projeto EntregApp

## Visão Geral
Sistema completo para controle e monitoramento de entregas de panfletos com tracking GPS, upload de fotos e processamento de arquivos KML do Google Maps.

## Estrutura do Projeto
```
projeto-entrega-panfletos/
├── backend/                 # API Node.js + Express + TypeScript
├── frontend-admin/          # Painel React para administradores
├── pwa-app/                # PWA para entregadores
├── docker-compose.yml      # PostgreSQL + PostGIS
└── README.md
```

## Configuração Inicial

### 1. Docker Compose (PostgreSQL + PostGIS)
Crie o arquivo `docker-compose.yml` na raiz:

```yaml
version: '3.8'
services:
  postgres:
    image: postgis/postgis:15-3.3
    container_name: entregapp_db
    environment:
      POSTGRES_USER: entregaapp
      POSTGRES_PASSWORD: senha123
      POSTGRES_DB: entrega_panfletos
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

### 2. Variáveis de Ambiente

#### backend/.env
```bash
NODE_ENV=development
PORT=3001

# Database
DATABASE_URL="postgresql://entregaapp:senha123@localhost:5432/entrega_panfletos"

# JWT
JWT_SECRET="entregapp-jwt-secret-muito-seguro-pelo-menos-32-caracteres-aqui"

# Google Maps
GOOGLE_MAPS_API_KEY="sua-chave-google-maps-api"

# Upload
MAX_FILE_SIZE=10485760
UPLOAD_PATH="./uploads"

# CORS
ALLOWED_ORIGINS="http://localhost:3000,http://localhost:5173"
```

#### frontend-admin/.env
```bash
REACT_APP_API_URL=http://localhost:3001/api
REACT_APP_GOOGLE_MAPS_API_KEY=sua-chave-google-maps-api
```

#### pwa-app/.env
```bash
REACT_APP_API_URL=http://localhost:3001/api
REACT_APP_GOOGLE_MAPS_API_KEY=sua-chave-google-maps-api
```

### 3. Scripts de Inicialização

#### setup.sh
```bash
#!/bin/bash
echo "🚀 Configurando EntregApp..."

# Criar estrutura
mkdir -p backend/src/{controllers,middleware,routes,services,utils,types}
mkdir -p backend/uploads/{kml,photos}
mkdir -p backend/prisma

mkdir -p frontend-admin/src/{components,pages,hooks,services,utils,types}
mkdir -p pwa-app/src/{components,pages,hooks,services,utils,types}
mkdir -p pwa-app/public/icons

echo "✅ Estrutura criada!"
echo "📋 Próximos passos:"
echo "1. docker-compose up -d"
echo "2. Configure cada módulo seguindo os arquivos 02, 03 e 04"
```

### 4. Arquivo KML de Teste
Crie `test-points.kml` para testes:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Document>
    <name>Pontos de Entrega - Arapiraca</name>
    <description>Pontos para teste da aplicação</description>
    
    <Placemark>
      <name>Centro de Arapiraca</name>
      <description>Praça central da cidade</description>
      <Point>
        <coordinates>-36.6619,-9.7506,0</coordinates>
      </Point>
    </Placemark>
    
    <Placemark>
      <name>Shopping Arapiraca</name>
      <description>Centro comercial</description>
      <Point>
        <coordinates>-36.6589,-9.7489,0</coordinates>
      </Point>
    </Placemark>
    
    <Placemark>
      <name>Terminal Rodoviário</name>
      <description>Terminal de ônibus</description>
      <Point>
        <coordinates>-36.6645,-9.7523,0</coordinates>
      </Point>
    </Placemark>
    
    <Placemark>
      <name>Universidade Federal</name>
      <description>Campus UFAL</description>
      <Point>
        <coordinates>-36.6578,-9.7434,0</coordinates>
      </Point>
    </Placemark>
    
    <Placemark>
      <name>Hospital Regional</name>
      <description>Hospital da região</description>
      <Point>
        <coordinates>-36.6712,-9.7567,0</coordinates>
      </Point>
    </Placemark>
  </Document>
</kml>
```

## Comandos de Inicialização

### Primeira execução:
```bash
# 1. Subir banco de dados
docker-compose up -d

# 2. Aguardar alguns segundos para o banco inicializar
sleep 10

# 3. Verificar se o banco está rodando
docker ps

# 4. Configurar cada módulo seguindo os próximos arquivos .md
```

### Verificação do ambiente:
```bash
# Testar conexão com banco
docker exec -it entregapp_db psql -U entregaapp -d entrega_panfletos -c "SELECT version();"

# Verificar extensão PostGIS
docker exec -it entregapp_db psql -U entregaapp -d entrega_panfletos -c "SELECT PostGIS_version();"
```

## Requisitos do Sistema

### Tecnologias Principais:
- **Backend**: Node.js + Express + TypeScript + Prisma
- **Admin**: React + TypeScript + Tailwind CSS
- **PWA**: React + PWA + Google Maps API
- **Banco**: PostgreSQL + PostGIS (Docker)

### APIs Necessárias:
- Google Maps JavaScript API (obrigatório)
- Chave com permissões para: Maps, Geocoding, Places (opcional)

### Portas Utilizadas:
- Backend: 3001
- Frontend Admin: 3000 ou 5173 (Vite)
- PWA: 3000 ou 5174 (Vite)
- PostgreSQL: 5432

## Próximos Passos

1. Execute este setup inicial
2. Configure o backend seguindo `02-backend-api.md`
3. Configure o frontend admin seguindo `03-frontend-admin.md`
4. Configure o PWA seguindo `04-pwa-entregadores.md`

## Estrutura de Desenvolvimento

### Ordem recomendada:
1. **Setup inicial** (este arquivo)
2. **Backend API** - Base da aplicação
3. **Frontend Admin** - Interface de gestão
4. **PWA Entregadores** - App de campo

### Estratégia de migração futura:
- Código estruturado para reutilização
- Hooks customizados abstratendo funcionalidades
- Services compartilhados entre plataformas
- Preparação para React Native