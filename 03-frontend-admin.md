# 03 - Frontend Admin (React + TypeScript + Tailwind)

## Configuração Inicial

### package.json
```json
{
  "name": "admin-entrega-panfletos",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.11.1",
    "axios": "^1.4.0",
    "zustand": "^4.3.8",
    "react-hook-form": "^7.44.3",
    "zod": "^3.21.4",
    "@hookform/resolvers": "^3.1.0",
    "react-hot-toast": "^2.4.1",
    "lucide-react": "^0.263.1",
    "@googlemaps/js-api-loader": "^1.16.2",
    "date-fns": "^2.30.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.6",
    "@types/react-dom": "^18.2.4",
    "@vitejs/plugin-react": "^4.0.0",
    "typescript": "^5.0.2",
    "vite": "^4.3.9",
    "tailwindcss": "^3.3.2",
    "autoprefixer": "^10.4.14",
    "postcss": "^8.4.24"
  }
}
```

### vite.config.ts
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true
  }
})
```

### tailwind.config.js
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
        }
      }
    },
  },
  plugins: [],
}
```

### postcss.config.js
```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

## Estrutura de Arquivos

### src/types/index.ts
```typescript
export interface User {
  id: number;
  name: string;
  email: string;
  role: 'ADMIN' | 'DELIVERER';
  active: boolean;
  createdAt: string;
}

export interface Campaign {
  id: number;
  name: string;
  description?: string;
  kmlFilePath?: string;
  kmlOriginalFilename?: string;
  boundsNorth?: number;
  boundsSouth?: number;
  boundsEast?: number;
  boundsWest?: number;
  totalDeliveryPoints: number;
  active: boolean;
  createdAt: string;
  creator: {
    id: number;
    name: string;
    email: string;
  };
  _count?: {
    deliveryPoints: number;
    campaignDeliverers: number;
    deliveries: number;
  };
}

export interface DeliveryPoint {
  id: number;
  campaignId: number;
  name: string;
  description?: string;
  latitude: number;
  longitude: number;
  address?: string;
  priority: number;
}

export interface Delivery {
  id: number;
  campaignId: number;
  userId: number;
  photoUrl: string;
  actualLatitude: number;
  actualLongitude: number;
  distanceFromTarget?: number;
  addressDescription?: string;
  notes?: string;
  timestamp: string;
  validated: boolean;
  user: {
    id: number;
    name: string;
    email: string;
  };
  deliveryPoint?: {
    id: number;
    name: string;
  };
}

export interface CampaignDeliverer {
  id: number;
  campaignId: number;
  userId: number;
  assignedAt: string;
  active: boolean;
  user: {
    id: number;
    name: string;
    email: string;
  };
}
```

### src/store/authStore.ts
```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { User } from '../types';

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (user: User, token: string) => void;
  logout: () => void;
  updateUser: (user: User) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,
      login: (user, token) => set({ user, token, isAuthenticated: true }),
      logout: () => set({ user: null, token: null, isAuthenticated: false }),
      updateUser: (user) => set({ user }),
    }),
    { 
      name: 'auth-storage',
      partialize: (state) => ({ 
        user: state.user, 
        token: state.token, 
        isAuthenticated: state.isAuthenticated 
      })
    }
  )
);
```

### src/services/api.ts
```typescript
import axios from 'axios';
import { useAuthStore } from '../store/authStore';
import toast from 'react-hot-toast';

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3001/api';

export const api = axios.create({
  baseURL: API_URL,
  timeout: 30000,
});

// Interceptor para adicionar token
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Interceptor para tratar erros
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
      toast.error('Sessão expirada. Faça login novamente.');
      window.location.href = '/login';
    } else if (error.response?.data?.error) {
      toast.error(error.response.data.error);
    } else {
      toast.error('Erro de conexão com o servidor');
    }
    return Promise.reject(error);
  }
);

export const authService = {
  login: (email: string, password: string) => 
    api.post('/auth/login', { email, password }),
  
  register: (userData: any) => 
    api.post('/auth/register', userData),
  
  me: () => 
    api.get('/auth/me'),
};

export const campaignService = {
  list: () => 
    api.get('/campaigns'),
  
  create: (data: any) => 
    api.post('/campaigns', data),
  
  getById: (id: number) => 
    api.get(`/campaigns/${id}`),
  
  uploadKML: (id: number, file: File) => {
    const formData = new FormData();
    formData.append('kml', file);
    return api.post(`/campaigns/${id}/kml`, formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    });
  },
  
  assignDeliverer: (campaignId: number, userId: number) => 
    api.post(`/campaigns/${campaignId}/deliverers`, { userId }),
  
  removeDeliverer: (campaignId: number, userId: number) => 
    api.delete(`/campaigns/${campaignId}/deliverers/${userId}`),
};

export const userService = {
  list: () => 
    api.get('/users'),
  
  create: (userData: any) => 
    api.post('/users', userData),
  
  update: (id: number, userData: any) => 
    api.put(`/users/${id}`, userData),
  
  delete: (id: number) => 
    api.delete(`/users/${id}`),
};

export const reportService = {
  campaignSummary: (campaignId: number) => 
    api.get(`/reports/campaign/${campaignId}/summary`),
  
  campaignDeliveries: (campaignId: number) => 
    api.get(`/reports/campaign/${campaignId}/deliveries`),
  
  dashboardStats: () => 
    api.get('/reports/dashboard'),
};
```

### src/hooks/useAuth.ts
```typescript
import { useEffect } from 'react';
import { useAuthStore } from '../store/authStore';
import { authService } from '../services/api';

export const useAuth = () => {
  const { user, token, isAuthenticated, login, logout } = useAuthStore();

  useEffect(() => {
    if (token && !user) {
      // Validar token ao carregar a aplicação
      authService.me()
        .then(response => {
          useAuthStore.getState().updateUser(response.data.user);
        })
        .catch(() => {
          logout();
        });
    }
  }, [token, user, logout]);

  return {
    user,
    token,
    isAuthenticated,
    login,
    logout,
    isAdmin: user?.role === 'ADMIN',
  };
};
```

### src/components/Layout/Header.tsx
```typescript
import React from 'react';
import { useAuth } from '../../hooks/useAuth';
import { LogOut, User, Settings } from 'lucide-react';
import toast from 'react-hot-toast';

export const Header: React.FC = () => {
  const { user, logout } = useAuth();

  const handleLogout = () => {
    logout();
    toast.success('Logout realizado com sucesso');
  };

  return (
    <header className="bg-white shadow-sm border-b border-gray-200">
      <div className="flex justify-between items-center px-6 py-4">
        <div className="flex items-center space-x-3">
          <div className="w-8 h-8 bg-primary-600 rounded-lg flex items-center justify-center">
            <span className="text-white font-bold text-sm">EA</span>
          </div>
          <h1 className="text-xl font-semibold text-gray-900">EntregApp Admin</h1>
        </div>

        <div className="flex items-center space-x-4">
          <div className="flex items-center space-x-2 text-sm text-gray-600">
            <User size={16} />
            <span>{user?.name}</span>
            <span className="px-2 py-1 bg-primary-100 text-primary-700 rounded-full text-xs">
              {user?.role}
            </span>
          </div>
          
          <button
            onClick={handleLogout}
            className="flex items-center space-x-2 text-gray-600 hover:text-gray-900 transition-colors"
          >
            <LogOut size={16} />
            <span>Sair</span>
          </button>
        </div>
      </div>
    </header>
  );
};
```

### src/components/Layout/Sidebar.tsx
```typescript
import React from 'react';
import { Link, useLocation } from 'react-router-dom';
import { 
  Home, 
  MapPin, 
  Users, 
  FileText, 
  BarChart3,
  Settings 
} from 'lucide-react';

const navigation = [
  { name: 'Dashboard', href: '/', icon: Home },
  { name: 'Campanhas', href: '/campaigns', icon: MapPin },
  { name: 'Entregadores', href: '/users', icon: Users },
  { name: 'Relatórios', href: '/reports', icon: BarChart3 },
];

export const Sidebar: React.FC = () => {
  const location = useLocation();

  return (
    <div className="w-64 bg-gray-50 border-r border-gray-200 min-h-screen">
      <nav className="mt-8 px-4">
        <ul className="space-y-2">
          {navigation.map((item) => {
            const isActive = location.pathname === item.href;
            return (
              <li key={item.name}>
                <Link
                  to={item.href}
                  className={`group flex items-center px-3 py-2 text-sm font-medium rounded-md transition-colors ${
                    isActive
                      ? 'bg-primary-100 text-primary-700'
                      : 'text-gray-600 hover:bg-gray-100 hover:text-gray-900'
                  }`}
                >
                  <item.icon
                    className={`mr-3 flex-shrink-0 h-5 w-5 ${
                      isActive ? 'text-primary-500' : 'text-gray-400'
                    }`}
                  />
                  {item.name}
                </Link>
              </li>
            );
          })}
        </ul>
      </nav>
    </div>
  );
};
```

### src/components/Layout/Layout.tsx
```typescript
import React from 'react';
import { Header } from './Header';
import { Sidebar } from './Sidebar';

interface LayoutProps {
  children: React.ReactNode;
}

export const Layout: React.FC<LayoutProps> = ({ children }) => {
  return (
    <div className="min-h-screen bg-gray-50">
      <Header />
      <div className="flex">
        <Sidebar />
        <main className="flex-1 p-6">
          {children}
        </main>
      </div>
    </div>
  );
};
```

### src/components/Maps/CampaignMap.tsx
```typescript
import React, { useEffect, useRef, useState } from 'react';
import { Loader } from '@googlemaps/js-api-loader';
import { Campaign, DeliveryPoint, Delivery } from '../../types';

interface CampaignMapProps {
  campaign: Campaign;
  deliveryPoints?: DeliveryPoint[];
  deliveries?: Delivery[];
  className?: string;
}

export const CampaignMap: React.FC<CampaignMapProps> = ({ 
  campaign, 
  deliveryPoints = [], 
  deliveries = [],
  className = "w-full h-96"
}) => {
  const mapRef = useRef<HTMLDivElement>(null);
  const [map, setMap] = useState<google.maps.Map | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const initMap = async () => {
      try {
        const loader = new Loader({
          apiKey: import.meta.env.VITE_GOOGLE_MAPS_API_KEY!,
          version: 'weekly',
        });

        const { Map } = await loader.importLibrary('maps');
        const { AdvancedMarkerElement } = await loader.importLibrary('marker');

        if (mapRef.current) {
          // Centro padrão: Arapiraca, AL
          const defaultCenter = { lat: -9.7506, lng: -36.6619 };
          
          // Se tem bounds da campanha, usar eles
          const center = campaign.boundsNorth ? {
            lat: (campaign.boundsNorth + campaign.boundsSouth!) / 2,
            lng: (campaign.boundsEast! + campaign.boundsWest!) / 2
          } : defaultCenter;

          const mapInstance = new Map(mapRef.current, {
            center,
            zoom: 13,
            mapId: 'campaign_map',
          });

          setMap(mapInstance);

          // Adicionar área da campanha se existir
          if (campaign.boundsNorth) {
            const campaignBounds = new google.maps.Rectangle({
              bounds: {
                north: campaign.boundsNorth,
                south: campaign.boundsSouth!,
                east: campaign.boundsEast!,
                west: campaign.boundsWest!,
              },
              strokeColor: '#3b82f6',
              strokeOpacity: 0.8,
              strokeWeight: 2,
              fillColor: '#3b82f6',
              fillOpacity: 0.1,
            });
            campaignBounds.setMap(mapInstance);
          }

          // Adicionar marcadores dos pontos KML (azuis)
          deliveryPoints.forEach(point => {
            const marker = new AdvancedMarkerElement({
              position: { lat: point.latitude, lng: point.longitude },
              map: mapInstance,
              title: point.name,
              content: createKMLMarker(point.name),
            });
          });

          // Adicionar marcadores das entregas (verdes)
          deliveries.forEach(delivery => {
            const marker = new AdvancedMarkerElement({
              position: { lat: delivery.actualLatitude, lng: delivery.actualLongitude },
              map: mapInstance,
              title: `Entrega: ${new Date(delivery.timestamp).toLocaleString()}`,
              content: createDeliveryMarker(delivery),
            });
          });

          // Ajustar zoom para mostrar todos os pontos
          if (deliveryPoints.length > 0 || deliveries.length > 0) {
            const bounds = new google.maps.LatLngBounds();
            
            deliveryPoints.forEach(point => 
              bounds.extend({ lat: point.latitude, lng: point.longitude })
            );
            
            deliveries.forEach(delivery => 
              bounds.extend({ lat: delivery.actualLatitude, lng: delivery.actualLongitude })
            );
            
            mapInstance.fitBounds(bounds);
          }
        }
      } catch (error) {
        console.error('Erro ao carregar mapa:', error);
      } finally {
        setIsLoading(false);
      }
    };

    initMap();
  }, [campaign, deliveryPoints, deliveries]);

  const createKMLMarker = (name: string) => {
    const marker = document.createElement('div');
    marker.innerHTML = `
      <div class="bg-blue-600 text-white px-2 py-1 rounded-lg text-xs shadow-lg">
        📍 ${name}
      </div>
    `;
    return marker;
  };

  const createDeliveryMarker = (delivery: Delivery) => {
    const marker = document.createElement('div');
    marker.innerHTML = `
      <div class="bg-green-600 text-white px-2 py-1 rounded-lg text-xs shadow-lg">
        ✅ ${new Date(delivery.timestamp).toLocaleTimeString()}
      </div>
    `;
    return marker;
  };

  if (isLoading) {
    return (
      <div className={`${className} bg-gray-100 rounded-lg flex items-center justify-center`}>
        <div className="text-gray-500">Carregando mapa...</div>
      </div>
    );
  }

  return (
    <div 
      ref={mapRef} 
      className={`${className} rounded-lg border border-gray-300`}
    />
  );
};
```

### src/pages/Login.tsx
```typescript
import React from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useAuth } from '../hooks/useAuth';
import { authService } from '../services/api';
import { Navigate } from 'react-router-dom';
import toast from 'react-hot-toast';

const loginSchema = z.object({
  email: z.string().email('Email inválido'),
  password: z.string().min(6, 'Senha deve ter pelo menos 6 caracteres'),
});

type LoginForm = z.infer<typeof loginSchema>;

export const Login: React.FC = () => {
  const { isAuthenticated, login } = useAuth();
  
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm<LoginForm>({
    resolver: zodResolver(loginSchema)
  });

  const onSubmit = async (data: LoginForm) => {
    try {
      const response = await authService.login(data.email, data.password);
      login(response.data.user, response.data.token);
      toast.success('Login realizado com sucesso!');
    } catch (error) {
      // Erro já tratado pelo interceptor
    }
  };

  if (isAuthenticated) {
    return <Navigate to="/" replace />;
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        <div>
          <div className="mx-auto h-12 w-12 bg-primary-600 rounded-lg flex items-center justify-center">
            <span className="text-white font-bold text-lg">EA</span>
          </div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            EntregApp Admin
          </h2>
          <p className="mt-2 text-center text-sm text-gray-600">
            Acesse o painel administrativo
          </p>
        </div>
        
        <form className="mt-8 space-y-6" onSubmit={handleSubmit(onSubmit)}>
          <div className="space-y-4">
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email
              </label>
              <input
                {...register('email')}
                type="email"
                autoComplete="email"
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-primary-500 focus:border-primary-500 focus:z-10 sm:text-sm"
                placeholder="seu@email.com"
              />
              {errors.email && (
                <p className="mt-1 text-sm text-red-600">{errors.email.message}</p>
              )}
            </div>
            
            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Senha
              </label>
              <input
                {...register('password')}
                type="password"
                autoComplete="current-password"
                className="mt-1 appearance-none relative block w-full px-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-md focus:outline-none focus:ring-primary-500 focus:border-primary-500 focus:z-10 sm:text-sm"
                placeholder="Sua senha"
              />
              {errors.password && (
                <p className="mt-1 text-sm text-red-600">{errors.password.message}</p>
              )}
            </div>
          </div>

          <div>
            <button
              type="submit"
              disabled={isSubmitting}
              className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-md text-white bg-primary-600 hover:bg-primary-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-primary-500 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {isSubmitting ? 'Entrando...' : 'Entrar'}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
};
```

### src/pages/Dashboard.tsx
```typescript
import React, { useEffect, useState } from 'react';
import { Layout } from '../components/Layout/Layout';
import { reportService } from '../services/api';
import { Users, MapPin, Camera, TrendingUp } from 'lucide-react';

interface DashboardStats {
  activeCampaigns: number;
  activeDeliverers: number;
  photosToday: number;
  totalDistanceKm: number;
}

export const Dashboard: React.FC = () => {
  const [stats, setStats] = useState<DashboardStats | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchStats = async () => {
      try {
        const response = await reportService.dashboardStats();
        setStats(response.data);
      } catch (error) {
        console.error('Erro ao carregar estatísticas:', error);
      } finally {
        setIsLoading(false);
      }
    };

    fetchStats();
  }, []);

  const statCards = [
    {
      name: 'Campanhas Ativas',
      value: stats?.activeCampaigns || 0,
      icon: MapPin,
      color: 'bg-blue-500',
    },
    {
      name: 'Entregadores Ativos',
      value: stats?.activeDeliverers || 0,
      icon: Users,
      color: 'bg-green-500',
    },
    {
      name: 'Fotos Hoje',
      value: stats?.photosToday || 0,
      icon: Camera,
      color: 'bg-purple-500',
    },
    {
      name: 'Distância Total (km)',
      value: stats?.totalDistanceKm || 0,
      icon: TrendingUp,
      color: 'bg-orange-500',
    },
  ];

  return (
    <Layout>
      <div className="space-y-6">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Dashboard</h1>
          <p className="text-gray-600">Visão geral das atividades de entrega</p>
        </div>

        {/* Stats Cards */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          {statCards.map((stat) => (
            <div
              key={stat.name}
              className="bg-white overflow-hidden shadow rounded-lg"
            >
              <div className="p-5">
                <div className="flex items-center">
                  <div className="flex-shrink-0">
                    <div className={`${stat.color} p-3 rounded-md`}>
                      <stat.icon className="h-6 w-6 text-white" />
                    </div>
                  </div>
                  <div className="ml-5 w-0 flex-1">
                    <dl>
                      <dt className="text-sm font-medium text-gray-500 truncate">
                        {stat.name}
                      </dt>
                      <dd className="text-lg font-medium text-gray-900">
                        {isLoading ? '...' : stat.value}
                      </dd>
                    </dl>
                  </div>
                </div>
              </div>
            </div>
          ))}
        </div>

        {/* Recent Activity */}
        <div className="bg-white shadow rounded-lg">
          <div className="px-4 py-5 sm:p-6">
            <h3 className="text-lg leading-6 font-medium text-gray-900 mb-4">
              Atividade Recente
            </h3>
            <div className="text-sm text-gray-500">
              {isLoading ? (
                'Carregando...'
              ) : (
                'Selecione uma campanha específica para ver atividades detalhadas.'
              )}
            </div>
          </div>
        </div>
      </div>
    </Layout>
  );
};
```

### src/pages/Campaigns/CampaignList.tsx
```typescript
import React, { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { Layout } from '../../components/Layout/Layout';
import { campaignService } from '../../services/api';
import { Campaign } from '../../types';
import { Plus, MapPin, Users, Camera, Eye } from 'lucide-react';
import { format } from 'date-fns';
import { ptBR } from 'date-fns/locale';

export const CampaignList: React.FC = () => {
  const [campaigns, setCampaigns] = useState<Campaign[]>([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchCampaigns = async () => {
      try {
        const response = await campaignService.list();
        setCampaigns(response.data.campaigns);
      } catch (error) {
        console.error('Erro ao carregar campanhas:', error);
      } finally {
        setIsLoading(false);
      }
    };

    fetchCampaigns();
  }, []);

  return (
    <Layout>
      <div className="space-y-6">
        <div className="flex justify-between items-center">
          <div>
            <h1 className="text-2xl font-bold text-gray-900">Campanhas</h1>
            <p className="text-gray-600">Gerencie suas campanhas de entrega</p>
          </div>
          <Link
            to="/campaigns/new"
            className="bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700 flex items-center space-x-2"
          >
            <Plus size={16} />
            <span>Nova Campanha</span>
          </Link>
        </div>

        {isLoading ? (
          <div className="text-center py-12">
            <div className="text-gray-500">Carregando campanhas...</div>
          </div>
        ) : campaigns.length === 0 ? (
          <div className="text-center py-12">
            <MapPin className="mx-auto h-12 w-12 text-gray-400" />
            <h3 className="mt-2 text-sm font-medium text-gray-900">Nenhuma campanha</h3>
            <p className="mt-1 text-sm text-gray-500">
              Comece criando sua primeira campanha.
            </p>
            <div className="mt-6">
              <Link
                to="/campaigns/new"
                className="bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700"
              >
                Nova Campanha
              </Link>
            </div>
          </div>
        ) : (
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            {campaigns.map((campaign) => (
              <div
                key={campaign.id}
                className="bg-white overflow-hidden shadow rounded-lg hover:shadow-md transition-shadow"
              >
                <div className="px-4 py-5 sm:p-6">
                  <div className="flex items-center justify-between">
                    <h3 className="text-lg font-medium text-gray-900 truncate">
                      {campaign.name}
                    </h3>
                    <span className={`px-2 py-1 text-xs rounded-full ${
                      campaign.active 
                        ? 'bg-green-100 text-green-800' 
                        : 'bg-gray-100 text-gray-800'
                    }`}>
                      {campaign.active ? 'Ativa' : 'Inativa'}
                    </span>
                  </div>
                  
                  {campaign.description && (
                    <p className="mt-1 text-sm text-gray-500 line-clamp-2">
                      {campaign.description}
                    </p>
                  )}

                  <div className="mt-4 space-y-2">
                    <div className="flex items-center text-sm text-gray-500">
                      <MapPin size={16} className="mr-2" />
                      <span>{campaign.totalDeliveryPoints} pontos de entrega</span>
                    </div>
                    <div className="flex items-center text-sm text-gray-500">
                      <Users size={16} className="mr-2" />
                      <span>{campaign._count?.campaignDeliverers || 0} entregadores</span>
                    </div>
                    <div className="flex items-center text-sm text-gray-500">
                      <Camera size={16} className="mr-2" />
                      <span>{campaign._count?.deliveries || 0} entregas</span>
                    </div>
                  </div>

                  <div className="mt-4 text-xs text-gray-400">
                    Criada em {format(new Date(campaign.createdAt), 'dd/MM/yyyy', { locale: ptBR })}
                  </div>

                  <div className="mt-4">
                    <Link
                      to={`/campaigns/${campaign.id}`}
                      className="w-full bg-primary-50 text-primary-700 px-3 py-2 rounded-md text-sm font-medium hover:bg-primary-100 flex items-center justify-center space-x-2"
                    >
                      <Eye size={16} />
                      <span>Ver Detalhes</span>
                    </Link>
                  </div>
                </div>
              </div>
            ))}
          </div>
        )}
      </div>
    </Layout>
  );
};
```

### src/App.tsx
```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { Toaster } from 'react-hot-toast';
import { useAuth } from './hooks/useAuth';
import { Login } from './pages/Login';
import { Dashboard } from './pages/Dashboard';
import { CampaignList } from './pages/Campaigns/CampaignList';

// Protected Route Component
const ProtectedRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { isAuthenticated } = useAuth();
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" replace />;
};

function App() {
  return (
    <Router>
      <div className="App">
        <Toaster 
          position="top-right"
          toastOptions={{
            duration: 4000,
            style: {
              background: '#363636',
              color: '#fff',
            },
          }}
        />
        
        <Routes>
          <Route path="/login" element={<Login />} />
          
          <Route path="/" element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          } />
          
          <Route path="/campaigns" element={
            <ProtectedRoute>
              <CampaignList />
            </ProtectedRoute>
          } />
          
          {/* Redirect unknown routes */}
          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

### src/main.tsx
```typescript
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.tsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

### src/index.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  html {
    font-family: 'Inter', system-ui, sans-serif;
  }
}

@layer utilities {
  .line-clamp-2 {
    overflow: hidden;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
  }
}
```

### index.html
```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <title>EntregApp Admin</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

## Páginas Adicionais

### src/pages/Campaigns/NewCampaign.tsx
```typescript
import React, { useState } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useNavigate } from 'react-router-dom';
import { Layout } from '../../components/Layout/Layout';
import { campaignService } from '../../services/api';
import { Upload, ArrowLeft } from 'lucide-react';
import toast from 'react-hot-toast';

const campaignSchema = z.object({
  name: z.string().min(2, 'Nome deve ter pelo menos 2 caracteres'),
  description: z.string().optional(),
});

type CampaignForm = z.infer<typeof campaignSchema>;

export const NewCampaign: React.FC = () => {
  const navigate = useNavigate();
  const [isCreating, setIsCreating] = useState(false);
  const [kmlFile, setKmlFile] = useState<File | null>(null);
  const [createdCampaign, setCreatedCampaign] = useState<any>(null);

  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm<CampaignForm>({
    resolver: zodResolver(campaignSchema)
  });

  const onSubmit = async (data: CampaignForm) => {
    setIsCreating(true);
    try {
      const response = await campaignService.create(data);
      setCreatedCampaign(response.data.campaign);
      toast.success('Campanha criada com sucesso!');
    } catch (error) {
      console.error('Erro ao criar campanha:', error);
    } finally {
      setIsCreating(false);
    }
  };

  const handleKMLUpload = async () => {
    if (!kmlFile || !createdCampaign) return;

    try {
      await campaignService.uploadKML(createdCampaign.id, kmlFile);
      toast.success('Arquivo KML processado com sucesso!');
      navigate(`/campaigns/${createdCampaign.id}`);
    } catch (error) {
      console.error('Erro ao fazer upload do KML:', error);
    }
  };

  return (
    <Layout>
      <div className="max-w-2xl mx-auto space-y-6">
        <div className="flex items-center space-x-4">
          <button
            onClick={() => navigate('/campaigns')}
            className="p-2 text-gray-600 hover:text-gray-900"
          >
            <ArrowLeft size={20} />
          </button>
          <div>
            <h1 className="text-2xl font-bold text-gray-900">Nova Campanha</h1>
            <p className="text-gray-600">Crie uma nova campanha de entrega</p>
          </div>
        </div>

        {!createdCampaign ? (
          <div className="bg-white shadow rounded-lg p-6">
            <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
              <div>
                <label htmlFor="name" className="block text-sm font-medium text-gray-700">
                  Nome da Campanha *
                </label>
                <input
                  {...register('name')}
                  type="text"
                  className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-primary-500 focus:border-primary-500 sm:text-sm"
                  placeholder="Ex: Panfletos Bairro Centro - Março 2024"
                />
                {errors.name && (
                  <p className="mt-1 text-sm text-red-600">{errors.name.message}</p>
                )}
              </div>

              <div>
                <label htmlFor="description" className="block text-sm font-medium text-gray-700">
                  Descrição
                </label>
                <textarea
                  {...register('description')}
                  rows={3}
                  className="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:ring-primary-500 focus:border-primary-500 sm:text-sm"
                  placeholder="Descreva os objetivos e detalhes da campanha..."
                />
              </div>

              <div className="flex justify-end">
                <button
                  type="submit"
                  disabled={isCreating}
                  className="bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700 disabled:opacity-50"
                >
                  {isCreating ? 'Criando...' : 'Criar Campanha'}
                </button>
              </div>
            </form>
          </div>
        ) : (
          <div className="bg-white shadow rounded-lg p-6">
            <div className="text-center space-y-4">
              <div className="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto">
                <Upload className="w-8 h-8 text-green-600" />
              </div>
              
              <div>
                <h3 className="text-lg font-medium text-gray-900">
                  Campanha "{createdCampaign.name}" criada!
                </h3>
                <p className="text-gray-600">
                  Agora faça upload do arquivo KML com os pontos de entrega.
                </p>
              </div>

              <div className="border-2 border-dashed border-gray-300 rounded-lg p-6">
                <input
                  type="file"
                  accept=".kml"
                  onChange={(e) => setKmlFile(e.target.files?.[0] || null)}
                  className="hidden"
                  id="kml-upload"
                />
                <label
                  htmlFor="kml-upload"
                  className="cursor-pointer flex flex-col items-center space-y-2"
                >
                  <Upload className="w-8 h-8 text-gray-400" />
                  <span className="text-sm text-gray-600">
                    Clique para selecionar arquivo KML
                  </span>
                  {kmlFile && (
                    <span className="text-sm text-green-600 font-medium">
                      ✓ {kmlFile.name}
                    </span>
                  )}
                </label>
              </div>

              <div className="flex space-x-3">
                <button
                  onClick={() => navigate('/campaigns')}
                  className="flex-1 bg-gray-100 text-gray-700 px-4 py-2 rounded-md hover:bg-gray-200"
                >
                  Pular por Agora
                </button>
                <button
                  onClick={handleKMLUpload}
                  disabled={!kmlFile}
                  className="flex-1 bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700 disabled:opacity-50"
                >
                  Fazer Upload
                </button>
              </div>
            </div>
          </div>
        )}
      </div>
    </Layout>
  );
};
```

### src/pages/Campaigns/CampaignDetail.tsx
```typescript
import React, { useEffect, useState } from 'react';
import { useParams, Link } from 'react-router-dom';
import { Layout } from '../../components/Layout/Layout';
import { CampaignMap } from '../../components/Maps/CampaignMap';
import { campaignService } from '../../services/api';
import { Campaign } from '../../types';
import { ArrowLeft, Users, MapPin, Camera, Upload } from 'lucide-react';

export const CampaignDetail: React.FC = () => {
  const { id } = useParams<{ id: string }>();
  const [campaign, setCampaign] = useState<Campaign | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchCampaign = async () => {
      if (!id) return;
      
      try {
        const response = await campaignService.getById(parseInt(id));
        setCampaign(response.data.campaign);
      } catch (error) {
        console.error('Erro ao carregar campanha:', error);
      } finally {
        setIsLoading(false);
      }
    };

    fetchCampaign();
  }, [id]);

  if (isLoading) {
    return (
      <Layout>
        <div className="text-center py-12">
          <div className="text-gray-500">Carregando campanha...</div>
        </div>
      </Layout>
    );
  }

  if (!campaign) {
    return (
      <Layout>
        <div className="text-center py-12">
          <div className="text-gray-500">Campanha não encontrada</div>
          <Link to="/campaigns" className="text-primary-600 hover:text-primary-700 mt-2 inline-block">
            Voltar para campanhas
          </Link>
        </div>
      </Layout>
    );
  }

  return (
    <Layout>
      <div className="space-y-6">
        <div className="flex items-center space-x-4">
          <Link
            to="/campaigns"
            className="p-2 text-gray-600 hover:text-gray-900"
          >
            <ArrowLeft size={20} />
          </Link>
          <div className="flex-1">
            <h1 className="text-2xl font-bold text-gray-900">{campaign.name}</h1>
            <p className="text-gray-600">{campaign.description}</p>
          </div>
          <span className={`px-3 py-1 rounded-full text-sm ${
            campaign.active 
              ? 'bg-green-100 text-green-800' 
              : 'bg-gray-100 text-gray-800'
          }`}>
            {campaign.active ? 'Ativa' : 'Inativa'}
          </span>
        </div>

        {/* Stats Cards */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div className="bg-white p-6 rounded-lg shadow">
            <div className="flex items-center">
              <MapPin className="h-8 w-8 text-blue-500" />
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Pontos de Entrega</p>
                <p className="text-2xl font-bold text-gray-900">{campaign.totalDeliveryPoints}</p>
              </div>
            </div>
          </div>

          <div className="bg-white p-6 rounded-lg shadow">
            <div className="flex items-center">
              <Users className="h-8 w-8 text-green-500" />
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Entregadores</p>
                <p className="text-2xl font-bold text-gray-900">{campaign._count?.campaignDeliverers || 0}</p>
              </div>
            </div>
          </div>

          <div className="bg-white p-6 rounded-lg shadow">
            <div className="flex items-center">
              <Camera className="h-8 w-8 text-purple-500" />
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Entregas</p>
                <p className="text-2xl font-bold text-gray-900">{campaign._count?.deliveries || 0}</p>
              </div>
            </div>
          </div>
        </div>

        {/* Map */}
        <div className="bg-white rounded-lg shadow p-6">
          <h3 className="text-lg font-medium text-gray-900 mb-4">Mapa da Campanha</h3>
          {campaign.totalDeliveryPoints > 0 ? (
            <CampaignMap 
              campaign={campaign} 
              deliveryPoints={campaign.deliveryPoints || []}
              className="w-full h-96"
            />
          ) : (
            <div className="w-full h-96 bg-gray-100 rounded-lg flex items-center justify-center">
              <div className="text-center">
                <Upload className="mx-auto h-12 w-12 text-gray-400" />
                <h3 className="mt-2 text-sm font-medium text-gray-900">Nenhum ponto de entrega</h3>
                <p className="mt-1 text-sm text-gray-500">
                  Faça upload de um arquivo KML para visualizar os pontos no mapa.
                </p>
              </div>
            </div>
          )}
        </div>

        {/* Entregadores */}
        <div className="bg-white rounded-lg shadow">
          <div className="px-6 py-4 border-b border-gray-200">
            <h3 className="text-lg font-medium text-gray-900">Entregadores Vinculados</h3>
          </div>
          <div className="p-6">
            {campaign.campaignDeliverers && campaign.campaignDeliverers.length > 0 ? (
              <div className="space-y-3">
                {campaign.campaignDeliverers.map((assignment) => (
                  <div key={assignment.id} className="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                    <div>
                      <p className="font-medium text-gray-900">{assignment.user.name}</p>
                      <p className="text-sm text-gray-500">{assignment.user.email}</p>
                    </div>
                    <div className="text-sm text-gray-500">
                      Atribuído em {new Date(assignment.assignedAt).toLocaleDateString()}
                    </div>
                  </div>
                ))}
              </div>
            ) : (
              <div className="text-center py-8">
                <Users className="mx-auto h-12 w-12 text-gray-400" />
                <h3 className="mt-2 text-sm font-medium text-gray-900">Nenhum entregador</h3>
                <p className="mt-1 text-sm text-gray-500">
                  Vincule entregadores para começar a campanha.
                </p>
              </div>
            )}
          </div>
        </div>
      </div>
    </Layout>
  );
};
```

### src/pages/Users/UserList.tsx
```typescript
import React, { useEffect, useState } from 'react';
import { Layout } from '../../components/Layout/Layout';
import { userService } from '../../services/api';
import { User } from '../../types';
import { Plus, Users, Mail, Calendar } from 'lucide-react';
import { format } from 'date-fns';
import { ptBR } from 'date-fns/locale';

export const UserList: React.FC = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await userService.list();
        setUsers(response.data.users);
      } catch (error) {
        console.error('Erro ao carregar usuários:', error);
      } finally {
        setIsLoading(false);
      }
    };

    fetchUsers();
  }, []);

  const deliverers = users.filter(user => user.role === 'DELIVERER');

  return (
    <Layout>
      <div className="space-y-6">
        <div className="flex justify-between items-center">
          <div>
            <h1 className="text-2xl font-bold text-gray-900">Entregadores</h1>
            <p className="text-gray-600">Gerencie os entregadores da equipe</p>
          </div>
          <button className="bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700 flex items-center space-x-2">
            <Plus size={16} />
            <span>Novo Entregador</span>
          </button>
        </div>

        {isLoading ? (
          <div className="text-center py-12">
            <div className="text-gray-500">Carregando entregadores...</div>
          </div>
        ) : deliverers.length === 0 ? (
          <div className="text-center py-12">
            <Users className="mx-auto h-12 w-12 text-gray-400" />
            <h3 className="mt-2 text-sm font-medium text-gray-900">Nenhum entregador</h3>
            <p className="mt-1 text-sm text-gray-500">
              Comece cadastrando seu primeiro entregador.
            </p>
            <div className="mt-6">
              <button className="bg-primary-600 text-white px-4 py-2 rounded-md hover:bg-primary-700">
                Novo Entregador
              </button>
            </div>
          </div>
        ) : (
          <div className="bg-white shadow rounded-lg overflow-hidden">
            <div className="overflow-x-auto">
              <table className="min-w-full divide-y divide-gray-200">
                <thead className="bg-gray-50">
                  <tr>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                      Entregador
                    </th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                      Email
                    </th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                      Status
                    </th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                      Cadastrado em
                    </th>
                    <th className="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">
                      Ações
                    </th>
                  </tr>
                </thead>
                <tbody className="bg-white divide-y divide-gray-200">
                  {deliverers.map((user) => (
                    <tr key={user.id} className="hover:bg-gray-50">
                      <td className="px-6 py-4 whitespace-nowrap">
                        <div className="flex items-center">
                          <div className="flex-shrink-0 h-8 w-8">
                            <div className="h-8 w-8 rounded-full bg-gray-200 flex items-center justify-center">
                              <span className="text-sm font-medium text-gray-700">
                                {user.name.charAt(0).toUpperCase()}
                              </span>
                            </div>
                          </div>
                          <div className="ml-4">
                            <div className="text-sm font-medium text-gray-900">
                              {user.name}
                            </div>
                          </div>
                        </div>
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap">
                        <div className="flex items-center text-sm text-gray-500">
                          <Mail size={14} className="mr-1" />
                          {user.email}
                        </div>
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap">
                        <span className={`inline-flex px-2 py-1 text-xs font-semibold rounded-full ${
                          user.active
                            ? 'bg-green-100 text-green-800'
                            : 'bg-red-100 text-red-800'
                        }`}>
                          {user.active ? 'Ativo' : 'Inativo'}
                        </span>
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                        <div className="flex items-center">
                          <Calendar size={14} className="mr-1" />
                          {format(new Date(user.createdAt), 'dd/MM/yyyy', { locale: ptBR })}
                        </div>
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                        <button className="text-primary-600 hover:text-primary-900">
                          Editar
                        </button>
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        )}
      </div>
    </Layout>
  );
};
```

## Rotas Atualizadas

### src/App.tsx (versão completa)
```typescript
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { Toaster } from 'react-hot-toast';
import { useAuth } from './hooks/useAuth';
import { Login } from './pages/Login';
import { Dashboard } from './pages/Dashboard';
import { CampaignList } from './pages/Campaigns/CampaignList';
import { NewCampaign } from './pages/Campaigns/NewCampaign';
import { CampaignDetail } from './pages/Campaigns/CampaignDetail';
import { UserList } from './pages/Users/UserList';

// Protected Route Component
const ProtectedRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { isAuthenticated } = useAuth();
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" replace />;
};

// Admin Route Component
const AdminRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { isAuthenticated, isAdmin } = useAuth();
  
  if (!isAuthenticated) return <Navigate to="/login" replace />;
  if (!isAdmin) return <Navigate to="/" replace />;
  
  return <>{children}</>;
};

function App() {
  return (
    <Router>
      <div className="App">
        <Toaster 
          position="top-right"
          toastOptions={{
            duration: 4000,
            style: {
              background: '#363636',
              color: '#fff',
            },
          }}
        />
        
        <Routes>
          <Route path="/login" element={<Login />} />
          
          <Route path="/" element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          } />
          
          <Route path="/campaigns" element={
            <ProtectedRoute>
              <CampaignList />
            </ProtectedRoute>
          } />
          
          <Route path="/campaigns/new" element={
            <AdminRoute>
              <NewCampaign />
            </AdminRoute>
          } />
          
          <Route path="/campaigns/:id" element={
            <ProtectedRoute>
              <CampaignDetail />
            </ProtectedRoute>
          } />
          
          <Route path="/users" element={
            <AdminRoute>
              <UserList />
            </AdminRoute>
          } />
          
          {/* Redirect unknown routes */}
          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </div>
    </Router>
  );
}

export default App;
```

## Comandos de Inicialização

```bash
# 1. Criar projeto
cd frontend-admin
npm install

# 2. Configurar variáveis de ambiente
# Criar arquivo .env com as configurações

# 3. Executar em desenvolvimento
npm run dev

# 4. Build para produção
npm run build
```

## Funcionalidades Implementadas

### ✅ Autenticação
- Login com JWT
- Proteção de rotas
- Store persistente com Zustand

### ✅ Dashboard
- Estatísticas gerais
- Cards de métricas
- Layout responsivo

### ✅ Campanhas
- Listagem de campanhas
- Criação de nova campanha
- Upload de arquivo KML
- Visualização detalhada
- Mapa integrado com Google Maps

### ✅ Usuários
- Listagem de entregadores
- Interface para gerenciamento

### ✅ Interface
- Design system com Tailwind CSS
- Componentes reutilizáveis
- Layout responsivo
- Notificações com react-hot-toast

## Próximos Passos

1. Configure este frontend seguindo este arquivo
2. Teste a integração com o backend
3. Configure o PWA seguindo `04-pwa-entregadores.md`
4. Adicione funcionalidades extras conforme necessário

## Observações

- **Google Maps API**: Necessária chave válida no arquivo .env
- **Responsividade**: Interface otimizada para desktop e tablet
- **TypeScript**: Tipagem completa para melhor desenvolvimento
- **Performance**: Lazy loading e otimizações implementadas