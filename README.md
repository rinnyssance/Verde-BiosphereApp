# Verde: Biosphere Dashboard

A comprehensive environmental monitoring platform for the Hampton Roads region, featuring real-time climate data, interactive mapping, and biosphere analytics.

## 🌿 Features

- **Real-time Environmental Data**: Live climate and water quality monitoring
- **Interactive Mapping**: Chesapeake Bay water quality visualization with Leaflet
- **Climate Monitoring**: Hampton Roads regional climate data
- **Water Quality Tracking**: USGS API integration for water quality parameters
- **NASA-inspired Design**: Professional dashboard with green-focused aesthetic

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Maps**: Leaflet + React-Leaflet
- **Charts**: Chart.js + React-Chartjs-2
- **APIs**: Open-Meteo, USGS NWIS

## 🛠️ Development

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Local Development
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🌐 Deployment

### Vercel (Recommended)

#### Option 1: GitHub Integration (Easiest)
1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Sign up/login with GitHub
4. Click "New Project"
5. Import your repository
6. Vercel will auto-detect Vite and deploy

#### Option 2: Vercel CLI
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from project directory
vercel

# Follow prompts:
# - Set up and deploy? Y
# - Which scope? (your account)
# - Link to existing project? N
# - Project name? verde-biosphere-dashboard
# - Directory? ./
# - Override settings? N
```

#### Option 3: Manual Upload
1. Build the project: `npm run build`
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Drag and drop the `dist` folder

### Environment Variables
No environment variables required - all APIs are public.

### Build Configuration
The project includes `vercel.json` with optimized settings:
- Framework detection: Vite
- SPA routing: All routes redirect to index.html
- Asset caching: 1 year for static assets
- Build command: `npm run build`
- Output directory: `dist`

## 📊 API Integrations

### Open-Meteo API
- **Purpose**: Real-time temperature data
- **Usage**: Click anywhere on map for temperature
- **Rate Limit**: No authentication required

### USGS NWIS API
- **Purpose**: Water quality data for Chesapeake Bay
- **Parameters**: pH, dissolved oxygen, temperature, turbidity, conductivity
- **Sites**: 7 monitoring stations in Hampton Roads region

## 🎨 Design System

### Color Palette
- **Primary**: Green variants (green-400, green-600, emerald-400)
- **Background**: Slate-900 (dark theme)
- **Accents**: Teal, lime, yellow for status indicators
- **Text**: White, green-200, green-300

### Components
- **Cards**: Rounded corners, green borders, hover effects
- **Buttons**: Green primary, red secondary, hover states
- **Navigation**: Sticky header with green active states
- **Maps**: Custom markers with color-coded water quality

## 🔧 Configuration Files

- `vercel.json`: Vercel deployment configuration
- `vite.config.ts`: Vite build configuration
- `tailwind.config.js`: Tailwind CSS configuration
- `tsconfig.json`: TypeScript configuration
- `postcss.config.js`: PostCSS configuration

## 📱 Responsive Design

- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Horizontal scrolling for water quality cards
- Responsive grid layouts

## 🌍 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📄 License

Built for environmental awareness and data-driven insights.

---

**Verde: Biosphere Dashboard** - Monitoring Earth's biosphere, one data point at a time. 🌱