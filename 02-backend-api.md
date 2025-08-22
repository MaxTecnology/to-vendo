# 02 - Backend API (Node.js + Express + TypeScript)

## Configuração Inicial

### package.json
```json
{
  "name": "backend-entrega-panfletos",
  "version": "1.0.0",
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "db:generate": "prisma generate",
    "db:push": "prisma db push",
    "db:migrate": "prisma migrate dev",
    "db:studio": "prisma studio"
  },
  "dependencies": {
    "express": "^4.18.2",
    "prisma": "^5.0.0",
    "@prisma/client": "^5.0.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.0",
    "multer": "^1.4.5-lts.1",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "zod": "^3.21.4",
    "xml2js": "^0.6.2",
    "sharp": "^0.32.1",
    "dotenv": "^16.1.4"
  },
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/bcryptjs": "^2.4.2",
    "@types/jsonwebtoken": "^9.0.2",
    "@types/multer": "^1.4.7",
    "@types/cors": "^2.8.13",
    "@types/xml2js": "^0.4.11",
    "typescript": "^5.1.3",
    "ts-node-dev": "^2.0.0"
  }
}
```

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Schema do Banco (Prisma)

### prisma/schema.prisma
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  name      String   @db.VarChar(100)
  email     String   @unique @db.VarChar(100)
  password  String   @db.VarChar(255)
  role      Role     @default(DELIVERER)
  active    Boolean  @default(true)
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  createdCampaigns    Campaign[]          @relation("CampaignCreator")
  campaignDeliverers  CampaignDeliverer[]
  workSessions        WorkSession[]
  deliveries          Delivery[]
  eventLogs           EventLog[]
  validatedDeliveries Delivery[]          @relation("DeliveryValidator")

  @@map("users")
}

model Campaign {
  id                   Int       @id @default(autoincrement())
  name                 String    @db.VarChar(200)
  description          String?   @db.Text
  kmlFilePath          String?   @map("kml_file_path") @db.VarChar(500)
  kmlOriginalFilename  String?   @map("kml_original_filename") @db.VarChar(200)
  boundsNorth          Float?    @map("bounds_north") @db.DoublePrecision
  boundsSouth          Float?    @map("bounds_south") @db.DoublePrecision
  boundsEast           Float?    @map("bounds_east") @db.DoublePrecision
  boundsWest           Float?    @map("bounds_west") @db.DoublePrecision
  totalDeliveryPoints  Int       @default(0) @map("total_delivery_points")
  active               Boolean   @default(true)
  createdBy            Int       @map("created_by")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  creator             User                  @relation("CampaignCreator", fields: [createdBy], references: [id])
  deliveryPoints      DeliveryPoint[]
  campaignDeliverers  CampaignDeliverer[]
  workSessions        WorkSession[]
  deliveries          Delivery[]
  eventLogs           EventLog[]

  @@map("campaigns")
}

model DeliveryPoint {
  id             Int      @id @default(autoincrement())
  campaignId     Int      @map("campaign_id")
  kmlPlacemarkId String?  @map("kml_placemark_id") @db.VarChar(100)
  name           String?  @db.VarChar(200)
  description    String?  @db.Text
  latitude       Float    @db.DoublePrecision
  longitude      Float    @db.DoublePrecision
  address        String?  @db.Text
  priority       Int      @default(1)
  createdAt      DateTime @default(now()) @map("created_at")

  campaign   Campaign   @relation(fields: [campaignId], references: [id], onDelete: Cascade)
  deliveries Delivery[]

  @@map("delivery_points")
}

model CampaignDeliverer {
  id         Int      @id @default(autoincrement())
  campaignId Int      @map("campaign_id")
  userId     Int      @map("user_id")
  assignedAt DateTime @default(now()) @map("assigned_at")
  active     Boolean  @default(true)

  campaign Campaign @relation(fields: [campaignId], references: [id], onDelete: Cascade)
  user     User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([campaignId, userId])
  @@map("campaign_deliverers")
}

model WorkSession {
  id              Int               @id @default(autoincrement())
  campaignId      Int               @map("campaign_id")
  userId          Int               @map("user_id")
  startTime       DateTime          @default(now()) @map("start_time")
  endTime         DateTime?         @map("end_time")
  totalDistanceKm Float?            @map("total_distance_km") @db.Decimal(8, 3)
  status          WorkSessionStatus @default(ACTIVE)

  campaign      Campaign       @relation(fields: [campaignId], references: [id])
  user          User           @relation(fields: [userId], references: [id])
  routeTracking RouteTracking[]
  deliveries    Delivery[]

  @@map("work_sessions")
}

model RouteTracking {
  id                   Int      @id @default(autoincrement())
  sessionId            Int      @map("session_id")
  latitude             Float    @db.DoublePrecision
  longitude            Float    @db.DoublePrecision
  accuracy             Float?   @db.Decimal(5, 2)
  speed                Float?   @db.Decimal(5, 2)
  timestamp            DateTime @default(now())
  batteryLevel         Int?     @map("battery_level")
  isInsideCampaignArea Boolean  @default(true) @map("is_inside_campaign_area")

  session WorkSession @relation(fields: [sessionId], references: [id], onDelete: Cascade)

  @@map("route_tracking")
}

model Delivery {
  id                  Int       @id @default(autoincrement())
  campaignId          Int       @map("campaign_id")
  userId              Int       @map("user_id")
  sessionId           Int?      @map("session_id")
  deliveryPointId     Int?      @map("delivery_point_id")
  photoUrl            String    @map("photo_url") @db.VarChar(500)
  photoFilename       String    @map("photo_filename") @db.VarChar(200)
  actualLatitude      Float     @map("actual_latitude") @db.DoublePrecision
  actualLongitude     Float     @map("actual_longitude") @db.DoublePrecision
  distanceFromTarget  Float?    @map("distance_from_target") @db.Decimal(8, 3)
  addressDescription  String?   @map("address_description") @db.Text
  notes               String?   @db.Text
  timestamp           DateTime  @default(now())
  validated           Boolean   @default(false)
  validatedBy         Int?      @map("validated_by")
  validatedAt         DateTime? @map("validated_at")

  campaign      Campaign       @relation(fields: [campaignId], references: [id])
  user          User           @relation(fields: [userId], references: [id])
  session       WorkSession?   @relation(fields: [sessionId], references: [id])
  deliveryPoint DeliveryPoint? @relation(fields: [deliveryPointId], references: [id])
  validator     User?          @relation("DeliveryValidator", fields: [validatedBy], references: [id])

  @@map("deliveries")
}

model EventLog {
  id         Int       @id @default(autoincrement())
  userId     Int       @map("user_id")
  campaignId Int?      @map("campaign_id")
  sessionId  Int?      @map("session_id")
  eventType  EventType @map("event_type")
  latitude   Float?    @db.DoublePrecision
  longitude  Float?    @db.DoublePrecision
  metadata   Json?
  timestamp  DateTime  @default(now())

  user     User      @relation(fields: [userId], references: [id])
  campaign Campaign? @relation(fields: [campaignId], references: [id])

  @@map("event_logs")
}

enum Role {
  ADMIN
  DELIVERER
}

enum WorkSessionStatus {
  ACTIVE
  PAUSED
  COMPLETED
}

enum EventType {
  AREA_EXIT
  AREA_ENTER
  SESSION_START
  SESSION_END
  PHOTO_TAKEN
  APP_CRASH
}
```

## Estrutura do Código

### src/server.ts
```typescript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import dotenv from 'dotenv';
import path from 'path';
import { router } from './routes';
import { errorHandler } from './middleware/errorHandler';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3001;

// Middlewares
app.use(helmet());
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
  credentials: true
}));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Servir arquivos estáticos (uploads)
app.use('/uploads', express.static(path.join(__dirname, '..', 'uploads')));

// Routes
app.use('/api', router);

// Error handling
app.use(errorHandler);

app.listen(PORT, () => {
  console.log(`🚀 Servidor rodando na porta ${PORT}`);
  console.log(`📱 Admin: http://localhost:3000`);
  console.log(`📱 PWA: http://localhost:5173`);
});
```

### src/utils/prisma.ts
```typescript
import { PrismaClient } from '@prisma/client';

export const prisma = new PrismaClient({
  log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
});

// Graceful shutdown
process.on('beforeExit', async () => {
  await prisma.$disconnect();
});
```

### src/utils/validation.ts
```typescript
import { z } from 'zod';

export const loginSchema = z.object({
  email: z.string().email('Email inválido'),
  password: z.string().min(6, 'Senha deve ter pelo menos 6 caracteres'),
});

export const createUserSchema = z.object({
  name: z.string().min(2, 'Nome deve ter pelo menos 2 caracteres'),
  email: z.string().email('Email inválido'),
  password: z.string().min(6, 'Senha deve ter pelo menos 6 caracteres'),
  role: z.enum(['ADMIN', 'DELIVERER']).default('DELIVERER'),
});

export const createCampaignSchema = z.object({
  name: z.string().min(2, 'Nome deve ter pelo menos 2 caracteres'),
  description: z.string().optional(),
});

export const deliverySchema = z.object({
  campaignId: z.string().transform(Number),
  latitude: z.string().transform(Number),
  longitude: z.string().transform(Number),
  accuracy: z.string().transform(Number).optional(),
  notes: z.string().optional(),
});
```

### src/middleware/auth.ts
```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { prisma } from '../utils/prisma';

interface AuthRequest extends Request {
  user?: {
    userId: number;
    role: string;
  };
}

export const authMiddleware = async (req: AuthRequest, res: Response, next: NextFunction) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'Token não fornecido' });
    }

    const token = authHeader.substring(7);
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as { userId: number; role: string };

    // Verificar se usuário ainda existe e está ativo
    const user = await prisma.user.findFirst({
      where: { id: decoded.userId, active: true },
      select: { id: true, role: true }
    });

    if (!user) {
      return res.status(401).json({ error: 'Usuário inválido' });
    }

    req.user = { userId: user.id, role: user.role };
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Token inválido' });
  }
};

export const adminMiddleware = (req: AuthRequest, res: Response, next: NextFunction) => {
  if (req.user?.role !== 'ADMIN') {
    return res.status(403).json({ error: 'Acesso negado. Apenas administradores.' });
  }
  next();
};
```

### src/middleware/upload.ts
```typescript
import multer from 'multer';
import path from 'path';
import fs from 'fs';

// Upload de KML
const kmlStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    const uploadPath = 'uploads/kml';
    if (!fs.existsSync(uploadPath)) {
      fs.mkdirSync(uploadPath, { recursive: true });
    }
    cb(null, uploadPath);
  },
  filename: (req, file, cb) => {
    const uniqueName = `campaign_${Date.now()}_${Math.round(Math.random() * 1E9)}.kml`;
    cb(null, uniqueName);
  }
});

// Upload de fotos
const photoStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    const { campaignId, userId } = req.body;
    const today = new Date().toISOString().split('T')[0];
    const uploadPath = `uploads/photos/campaign_${campaignId}/user_${userId}/${today}`;
    
    if (!fs.existsSync(uploadPath)) {
      fs.mkdirSync(uploadPath, { recursive: true });
    }
    cb(null, uploadPath);
  },
  filename: (req, file, cb) => {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const filename = `delivery_${Date.now()}_${timestamp}.jpg`;
    cb(null, filename);
  }
});

export const uploadKML = multer({
  storage: kmlStorage,
  fileFilter: (req, file, cb) => {
    if (file.mimetype === 'application/vnd.google-earth.kml+xml' || 
        file.originalname.toLowerCase().endsWith('.kml')) {
      cb(null, true);
    } else {
      cb(new Error('Apenas arquivos KML são permitidos'));
    }
  },
  limits: { fileSize: 10 * 1024 * 1024 } // 10MB
});

export const uploadPhoto = multer({
  storage: photoStorage,
  fileFilter: (req, file, cb) => {
    if (file.mimetype.startsWith('image/')) {
      cb(null, true);
    } else {
      cb(new Error('Apenas imagens são permitidas'));
    }
  },
  limits: { fileSize: 5 * 1024 * 1024 } // 5MB
});
```

### src/services/kmlService.ts
```typescript
import xml2js from 'xml2js';
import fs from 'fs/promises';
import { prisma } from '../utils/prisma';

interface KMLPoint {
  name?: string;
  description?: string;
  coordinates: [number, number]; // [lng, lat]
}

interface ProcessedKML {
  points: KMLPoint[];
  bounds: {
    north: number;
    south: number;
    east: number;
    west: number;
  };
  metadata: {
    totalPoints: number;
    filename: string;
  };
}

export class KMLService {
  async processKMLFile(filePath: string, originalFilename: string): Promise<ProcessedKML> {
    try {
      const xmlContent = await fs.readFile(filePath, 'utf-8');
      const parser = new xml2js.Parser({ explicitArray: false, ignoreAttrs: false });
      const result = await parser.parseStringPromise(xmlContent);
      
      const points: KMLPoint[] = [];
      const placemarks = this.extractPlacemarks(result);
      
      for (const placemark of placemarks) {
        const point = this.extractPointFromPlacemark(placemark);
        if (point) {
          points.push(point);
        }
      }

      if (points.length === 0) {
        throw new Error('Nenhum ponto válido encontrado no arquivo KML');
      }

      const bounds = this.calculateBounds(points);
      
      return {
        points,
        bounds,
        metadata: {
          totalPoints: points.length,
          filename: originalFilename
        }
      };
    } catch (error) {
      throw new Error(`Erro ao processar arquivo KML: ${error.message}`);
    }
  }

  private extractPlacemarks(kmlData: any): any[] {
    try {
      // Estrutura pode variar: kml.Document.Placemark ou kml.Placemark
      let placemarks = [];
      
      if (kmlData?.kml?.Document?.Placemark) {
        placemarks = Array.isArray(kmlData.kml.Document.Placemark) 
          ? kmlData.kml.Document.Placemark 
          : [kmlData.kml.Document.Placemark];
      } else if (kmlData?.kml?.Placemark) {
        placemarks = Array.isArray(kmlData.kml.Placemark) 
          ? kmlData.kml.Placemark 
          : [kmlData.kml.Placemark];
      }
      
      return placemarks;
    } catch (error) {
      console.error('Erro ao extrair placemarks:', error);
      return [];
    }
  }

  private extractPointFromPlacemark(placemark: any): KMLPoint | null {
    try {
      const name = placemark.name || '';
      const description = placemark.description || '';
      
      // Verificar se tem geometria Point
      if (!placemark.Point?.coordinates) {
        return null;
      }
      
      const coordString = placemark.Point.coordinates.toString().trim();
      const coords = coordString.split(',');
      
      if (coords.length < 2) {
        return null;
      }
      
      const lng = parseFloat(coords[0]);
      const lat = parseFloat(coords[1]);
      
      if (isNaN(lat) || isNaN(lng)) {
        return null;
      }
      
      // Validar coordenadas (Brasil aproximadamente)
      if (lat < -35 || lat > 5 || lng < -75 || lng > -30) {
        console.warn(`Coordenadas fora do Brasil: ${lat}, ${lng}`);
      }
      
      return {
        name: name.toString(),
        description: description.toString(),
        coordinates: [lng, lat]
      };
    } catch (error) {
      console.error('Erro ao extrair ponto:', error);
      return null;
    }
  }

  private calculateBounds(points: KMLPoint[]) {
    if (points.length === 0) {
      return { north: 0, south: 0, east: 0, west: 0 };
    }

    let north = -90, south = 90, east = -180, west = 180;

    for (const point of points) {
      const [lng, lat] = point.coordinates;
      north = Math.max(north, lat);
      south = Math.min(south, lat);
      east = Math.max(east, lng);
      west = Math.min(west, lng);
    }

    // Adicionar margem de segurança (500 metros aproximadamente)
    const margin = 0.005;
    return { 
      north: north + margin, 
      south: south - margin, 
      east: east + margin, 
      west: west - margin 
    };
  }

  async savePointsToDatabase(campaignId: number, points: KMLPoint[]) {
    const deliveryPoints = points.map((point, index) => ({
      campaignId,
      name: point.name || `Ponto ${index + 1}`,
      description: point.description || '',
      latitude: point.coordinates[1],
      longitude: point.coordinates[0],
      kmlPlacemarkId: `kml_${Date.now()}_${index}`,
      priority: 1
    }));

    await prisma.deliveryPoint.createMany({
      data: deliveryPoints
    });

    return deliveryPoints.length;
  }

  async updateCampaignBounds(campaignId: number, bounds: any) {
    await prisma.campaign.update({
      where: { id: campaignId },
      data: {
        boundsNorth: bounds.north,
        boundsSouth: bounds.south,
        boundsEast: bounds.east,
        boundsWest: bounds.west
      }
    });
  }
}
```

### src/controllers/authController.ts
```typescript
import { Request, Response } from 'express';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { prisma } from '../utils/prisma';
import { loginSchema, createUserSchema } from '../utils/validation';

export const authController = {
  async login(req: Request, res: Response) {
    try {
      const { email, password } = loginSchema.parse(req.body);
      
      const user = await prisma.user.findUnique({
        where: { email },
        select: { 
          id: true, 
          name: true, 
          email: true, 
          password: true, 
          role: true, 
          active: true 
        }
      });

      if (!user || !user.active) {
        return res.status(401).json({ error: 'Credenciais inválidas' });
      }

      const validPassword = await bcrypt.compare(password, user.password);
      if (!validPassword) {
        return res.status(401).json({ error: 'Credenciais inválidas' });
      }

      const token = jwt.sign(
        { userId: user.id, role: user.role },
        process.env.JWT_SECRET!,
        { expiresIn: '8h' }
      );

      const { password: _, ...userWithoutPassword } = user;
      res.json({ user: userWithoutPassword, token });
    } catch (error) {
      console.error('Erro no login:', error);
      res.status(400).json({ error: 'Dados inválidos' });
    }
  },

  async register(req: Request, res: Response) {
    try {
      const userData = createUserSchema.parse(req.body);
      
      const existingUser = await prisma.user.findUnique({
        where: { email: userData.email }
      });

      if (existingUser) {
        return res.status(400).json({ error: 'Email já cadastrado' });
      }

      const hashedPassword = await bcrypt.hash(userData.password, 10);
      
      const user = await prisma.user.create({
        data: {
          ...userData,
          password: hashedPassword
        },
        select: { id: true, name: true, email: true, role: true, active: true }
      });

      res.status(201).json({ user });
    } catch (error) {
      console.error('Erro no registro:', error);
      res.status(400).json({ error: 'Dados inválidos' });
    }
  },

  async me(req: any, res: Response) {
    try {
      const user = await prisma.user.findUnique({
        where: { id: req.user.userId },
        select: { id: true, name: true, email: true, role: true, active: true }
      });

      if (!user) {
        return res.status(404).json({ error: 'Usuário não encontrado' });
      }

      res.json({ user });
    } catch (error) {
      console.error('Erro ao buscar usuário:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  }
};
```

### src/controllers/campaignController.ts
```typescript
import { Request, Response } from 'express';
import { prisma } from '../utils/prisma';
import { createCampaignSchema } from '../utils/validation';
import { KMLService } from '../services/kmlService';

const kmlService = new KMLService();

export const campaignController = {
  async create(req: any, res: Response) {
    try {
      const campaignData = createCampaignSchema.parse(req.body);
      
      const campaign = await prisma.campaign.create({
        data: {
          ...campaignData,
          createdBy: req.user.userId
        },
        include: {
          creator: {
            select: { id: true, name: true, email: true }
          }
        }
      });

      res.status(201).json({ campaign });
    } catch (error) {
      console.error('Erro ao criar campanha:', error);
      res.status(400).json({ error: 'Dados inválidos' });
    }
  },

  async uploadKML(req: any, res: Response) {
    try {
      if (!req.file) {
        return res.status(400).json({ error: 'Arquivo KML não fornecido' });
      }

      const campaignId = parseInt(req.params.id);
      
      // Verificar se campanha existe e usuário tem permissão
      const campaign = await prisma.campaign.findFirst({
        where: { 
          id: campaignId,
          createdBy: req.user.userId
        }
      });

      if (!campaign) {
        return res.status(404).json({ error: 'Campanha não encontrada' });
      }

      // Processar arquivo KML
      const processedKML = await kmlService.processKMLFile(
        req.file.path, 
        req.file.originalname
      );

      // Salvar pontos no banco
      const totalPoints = await kmlService.savePointsToDatabase(
        campaignId, 
        processedKML.points
      );

      // Atualizar campanha com informações do KML
      await prisma.campaign.update({
        where: { id: campaignId },
        data: {
          kmlFilePath: req.file.path,
          kmlOriginalFilename: req.file.originalname,
          totalDeliveryPoints: totalPoints,
          boundsNorth: processedKML.bounds.north,
          boundsSouth: processedKML.bounds.south,
          boundsEast: processedKML.bounds.east,
          boundsWest: processedKML.bounds.west
        }
      });

      res.json({
        message: 'KML processado com sucesso',
        totalPoints,
        bounds: processedKML.bounds,
        points: processedKML.points
      });
    } catch (error) {
      console.error('Erro ao processar KML:', error);
      res.status(400).json({ error: error.message });
    }
  },

  async list(req: any, res: Response) {
    try {
      const campaigns = await prisma.campaign.findMany({
        where: req.user.role === 'ADMIN' ? {} : { createdBy: req.user.userId },
        include: {
          creator: {
            select: { id: true, name: true, email: true }
          },
          _count: {
            select: {
              deliveryPoints: true,
              campaignDeliverers: true,
              deliveries: true
            }
          }
        },
        orderBy: { createdAt: 'desc' }
      });

      res.json({ campaigns });
    } catch (error) {
      console.error('Erro ao listar campanhas:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async getById(req: any, res: Response) {
    try {
      const campaignId = parseInt(req.params.id);
      
      const campaign = await prisma.campaign.findFirst({
        where: { 
          id: campaignId,
          ...(req.user.role !== 'ADMIN' && { createdBy: req.user.userId })
        },
        include: {
          creator: {
            select: { id: true, name: true, email: true }
          },
          deliveryPoints: true,
          campaignDeliverers: {
            include: {
              user: {
                select: { id: true, name: true, email: true }
              }
            }
          },
          _count: {
            select: {
              deliveries: true,
              workSessions: true
            }
          }
        }
      });

      if (!campaign) {
        return res.status(404).json({ error: 'Campanha não encontrada' });
      }

      res.json({ campaign });
    } catch (error) {
      console.error('Erro ao buscar campanha:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async assignDeliverer(req: any, res: Response) {
    try {
      const campaignId = parseInt(req.params.id);
      const { userId } = req.body;

      // Verificar se campanha existe
      const campaign = await prisma.campaign.findFirst({
        where: { 
          id: campaignId,
          createdBy: req.user.userId
        }
      });

      if (!campaign) {
        return res.status(404).json({ error: 'Campanha não encontrada' });
      }

      // Verificar se usuário é entregador
      const deliverer = await prisma.user.findFirst({
        where: { id: userId, role: 'DELIVERER', active: true }
      });

      if (!deliverer) {
        return res.status(400).json({ error: 'Entregador não encontrado' });
      }

      // Verificar se já está vinculado
      const existing = await prisma.campaignDeliverer.findFirst({
        where: { campaignId, userId }
      });

      if (existing) {
        return res.status(400).json({ error: 'Entregador já vinculado à campanha' });
      }

      // Criar vinculação
      const assignment = await prisma.campaignDeliverer.create({
        data: { campaignId, userId },
        include: {
          user: {
            select: { id: true, name: true, email: true }
          }
        }
      });

      res.status(201).json({ assignment });
    } catch (error) {
      console.error('Erro ao vincular entregador:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async removeDeliverer(req: any, res: Response) {
    try {
      const campaignId = parseInt(req.params.campaignId);
      const userId = parseInt(req.params.userId);

      const deleted = await prisma.campaignDeliverer.deleteMany({
        where: { campaignId, userId }
      });

      if (deleted.count === 0) {
        return res.status(404).json({ error: 'Vinculação não encontrada' });
      }

      res.json({ message: 'Entregador removido da campanha' });
    } catch (error) {
      console.error('Erro ao remover entregador:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  }
};
```

### src/controllers/delivererController.ts
```typescript
import { Request, Response } from 'express';
import { prisma } from '../utils/prisma';
import { deliverySchema } from '../utils/validation';
import sharp from 'sharp';

export const delivererController = {
  async getMyCampaign(req: any, res: Response) {
    try {
      const assignment = await prisma.campaignDeliverer.findFirst({
        where: { 
          userId: req.user.userId, 
          active: true 
        },
        include: {
          campaign: {
            include: {
              deliveryPoints: true
            }
          }
        },
        orderBy: { assignedAt: 'desc' }
      });

      if (!assignment) {
        return res.status(404).json({ error: 'Nenhuma campanha ativa encontrada' });
      }

      res.json({ campaign: assignment.campaign });
    } catch (error) {
      console.error('Erro ao buscar campanha:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async startSession(req: any, res: Response) {
    try {
      const { campaignId } = req.body;

      // Verificar se já tem sessão ativa
      const activeSession = await prisma.workSession.findFirst({
        where: {
          userId: req.user.userId,
          status: 'ACTIVE'
        }
      });

      if (activeSession) {
        return res.status(400).json({ error: 'Já existe uma sessão ativa' });
      }

      const session = await prisma.workSession.create({
        data: {
          campaignId,
          userId: req.user.userId,
          status: 'ACTIVE'
        }
      });

      // Log do evento
      await prisma.eventLog.create({
        data: {
          userId: req.user.userId,
          campaignId,
          sessionId: session.id,
          eventType: 'SESSION_START'
        }
      });

      res.status(201).json({ session });
    } catch (error) {
      console.error('Erro ao iniciar sessão:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async endSession(req: any, res: Response) {
    try {
      const activeSession = await prisma.workSession.findFirst({
        where: {
          userId: req.user.userId,
          status: 'ACTIVE'
        }
      });

      if (!activeSession) {
        return res.status(404).json({ error: 'Nenhuma sessão ativa encontrada' });
      }

      // Calcular distância total (simplificado)
      const routePoints = await prisma.routeTracking.findMany({
        where: { sessionId: activeSession.id },
        orderBy: { timestamp: 'asc' }
      });

      let totalDistance = 0;
      for (let i = 1; i < routePoints.length; i++) {
        const prev = routePoints[i - 1];
        const curr = routePoints[i];
        // Fórmula simplificada para distância
        const distance = Math.sqrt(
          Math.pow(curr.latitude - prev.latitude, 2) + 
          Math.pow(curr.longitude - prev.longitude, 2)
        ) * 111; // Aproximação em km
        totalDistance += distance;
      }

      const updatedSession = await prisma.workSession.update({
        where: { id: activeSession.id },
        data: {
          status: 'COMPLETED',
          endTime: new Date(),
          totalDistanceKm: totalDistance
        }
      });

      // Log do evento
      await prisma.eventLog.create({
        data: {
          userId: req.user.userId,
          campaignId: activeSession.campaignId,
          sessionId: activeSession.id,
          eventType: 'SESSION_END'
        }
      });

      res.json({ session: updatedSession });
    } catch (error) {
      console.error('Erro ao finalizar sessão:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async addRoutePoint(req: any, res: Response) {
    try {
      const { sessionId, latitude, longitude, accuracy, speed, batteryLevel } = req.body;

      // Verificar se sessão é do usuário
      const session = await prisma.workSession.findFirst({
        where: { id: sessionId, userId: req.user.userId, status: 'ACTIVE' },
        include: { campaign: true }
      });

      if (!session) {
        return res.status(404).json({ error: 'Sessão não encontrada' });
      }

      // Verificar se está dentro da área da campanha
      const campaign = session.campaign;
      const isInsideArea = latitude >= campaign.boundsSouth! &&
                          latitude <= campaign.boundsNorth! &&
                          longitude >= campaign.boundsWest! &&
                          longitude <= campaign.boundsEast!;

      const routePoint = await prisma.routeTracking.create({
        data: {
          sessionId,
          latitude,
          longitude,
          accuracy,
          speed,
          batteryLevel,
          isInsideCampaignArea: isInsideArea
        }
      });

      // Se saiu da área, criar log
      if (!isInsideArea) {
        await prisma.eventLog.create({
          data: {
            userId: req.user.userId,
            campaignId: session.campaignId,
            sessionId,
            eventType: 'AREA_EXIT',
            latitude,
            longitude
          }
        });
      }

      res.status(201).json({ routePoint, isInsideArea });
    } catch (error) {
      console.error('Erro ao adicionar ponto de rota:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async createDelivery(req: any, res: Response) {
    try {
      if (!req.file) {
        return res.status(400).json({ error: 'Foto não fornecida' });
      }

      const deliveryData = deliverySchema.parse(req.body);

      // Otimizar imagem
      const optimizedImagePath = req.file.path.replace('.jpg', '_optimized.jpg');
      await sharp(req.file.path)
        .resize(1200, 1200, { fit: 'inside', withoutEnlargement: true })
        .jpeg({ quality: 80 })
        .toFile(optimizedImagePath);

      // Buscar ponto KML mais próximo
      const deliveryPoints = await prisma.deliveryPoint.findMany({
        where: { campaignId: deliveryData.campaignId }
      });

      let closestPoint = null;
      let minDistance = Infinity;

      for (const point of deliveryPoints) {
        const distance = Math.sqrt(
          Math.pow(point.latitude - deliveryData.latitude, 2) +
          Math.pow(point.longitude - deliveryData.longitude, 2)
        ) * 111000; // metros

        if (distance < minDistance) {
          minDistance = distance;
          closestPoint = point;
        }
      }

      // Buscar sessão ativa
      const activeSession = await prisma.workSession.findFirst({
        where: { userId: req.user.userId, status: 'ACTIVE' }
      });

      const delivery = await prisma.delivery.create({
        data: {
          campaignId: deliveryData.campaignId,
          userId: req.user.userId,
          sessionId: activeSession?.id,
          deliveryPointId: minDistance < 100 ? closestPoint?.id : null, // 100m tolerance
          photoUrl: `/uploads/${optimizedImagePath.split('/uploads/')[1]}`,
          photoFilename: req.file.filename,
          actualLatitude: deliveryData.latitude,
          actualLongitude: deliveryData.longitude,
          distanceFromTarget: minDistance,
          notes: deliveryData.notes
        },
        include: {
          deliveryPoint: true
        }
      });

      // Log do evento
      await prisma.eventLog.create({
        data: {
          userId: req.user.userId,
          campaignId: deliveryData.campaignId,
          sessionId: activeSession?.id,
          eventType: 'PHOTO_TAKEN',
          latitude: deliveryData.latitude,
          longitude: deliveryData.longitude,
          metadata: {
            deliveryId: delivery.id,
            distanceFromTarget: minDistance
          }
        }
      });

      res.status(201).json({ 
        delivery,
        distanceFromTarget: minDistance,
        isNearKMLPoint: minDistance < 100
      });
    } catch (error) {
      console.error('Erro ao criar entrega:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  },

  async getMyDeliveries(req: any, res: Response) {
    try {
      const { campaignId } = req.query;
      const today = new Date();
      today.setHours(0, 0, 0, 0);

      const deliveries = await prisma.delivery.findMany({
        where: {
          userId: req.user.userId,
          ...(campaignId && { campaignId: parseInt(campaignId as string) }),
          timestamp: { gte: today }
        },
        include: {
          deliveryPoint: {
            select: { name: true }
          }
        },
        orderBy: { timestamp: 'desc' }
      });

      res.json({ deliveries });
    } catch (error) {
      console.error('Erro ao buscar entregas:', error);
      res.status(500).json({ error: 'Erro interno do servidor' });
    }
  }
};
```

### src/routes/index.ts
```typescript
import { Router } from 'express';
import { authRoutes } from './authRoutes';
import { campaignRoutes } from './campaignRoutes';
import { delivererRoutes } from './delivererRoutes';
import { userRoutes } from './userRoutes';

const router = Router();

router.use('/auth', authRoutes);
router.use('/campaigns', campaignRoutes);
router.use('/deliverer', delivererRoutes);
router.use('/users', userRoutes);

export { router };
```

### src/routes/authRoutes.ts
```typescript
import { Router } from 'express';
import { authController } from '../controllers/authController';
import { authMiddleware } from '../middleware/auth';

const router = Router();

router.post('/login', authController.login);
router.post('/register', authController.register);
router.get('/me', authMiddleware, authController.me);

export { authRoutes: router };
```

### src/routes/campaignRoutes.ts
```typescript
import { Router } from 'express';
import { campaignController } from '../controllers/campaignController';
import { authMiddleware, adminMiddleware } from '../middleware/auth';
import { uploadKML } from '../middleware/upload';

const router = Router();

router.use(authMiddleware);

router.post('/', adminMiddleware, campaignController.create);
router.get('/', campaignController.list);
router.get('/:id', campaignController.getById);
router.post('/:id/kml', adminMiddleware, uploadKML.single('kml'), campaignController.uploadKML);
router.post('/:id/deliverers', adminMiddleware, campaignController.assignDeliverer);
router.delete('/:campaignId/deliverers/:userId', adminMiddleware, campaignController.removeDeliverer);

export { authRoutes: router };
```

### src/routes/delivererRoutes.ts
```typescript
import { Router } from 'express';
import { delivererController } from '../controllers/delivererController';
import { authMiddleware } from '../middleware/auth';
import { uploadPhoto } from '../middleware/upload';

const router = Router();

router.use(authMiddleware);

router.get('/campaign', delivererController.getMyCampaign);
router.post('/session/start', delivererController.startSession);
router.put('/session/end', delivererController.endSession);
router.post('/tracking', delivererController.addRoutePoint);
router.post('/delivery', uploadPhoto.single('photo'), delivererController.createDelivery);
router.get('/deliveries', delivererController.getMyDeliveries);

export { authRoutes: router };
```

### src/middleware/errorHandler.ts
```typescript
import { Request, Response, NextFunction } from 'express';

export const errorHandler = (
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  console.error('Error:', error);

  if (error.message.includes('Apenas')) {
    return res.status(400).json({ error: error.message });
  }

  res.status(500).json({ 
    error: 'Erro interno do servidor',
    ...(process.env.NODE_ENV === 'development' && { details: error.message })
  });
};
```

## Comandos de Inicialização

```bash
# 1. Instalar dependências
cd backend
npm install

# 2. Configurar banco
npx prisma generate
npx prisma db push

# 3. Executar em desenvolvimento
npm run dev

# 4. Testar endpoints
curl http://localhost:3001/api/auth/login
```

## Próximos Passos

1. Configure este backend seguindo este arquivo
2. Teste os endpoints com Postman/Insomnia
3. Configure o frontend admin (`03-frontend-admin.md`)
4. Configure o PWA (`04-pwa-entregadores.md`)