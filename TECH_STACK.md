# Coobifl Tech Stack & Deployment Summary

## **Tech Stack**

### **Frontend**
- **Framework**: Express.js (server-side rendering)
- **Template Engine**: EJS (Embedded JavaScript)
- **Styling**: Plain CSS with responsive grid layout
- **JavaScript**: Vanilla JS for interactivity

### **Backend**
- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Database**: MongoDB (NoSQL)
- **ODM**: Mongoose (for MongoDB schemas/models)
- **API Integration**:
  - Walmart Open API (for Walmart products)
  - SERPAPI (for Amazon product data - if needed)

### **Key npm Packages**
- `express` - Web framework
- `mongoose` - MongoDB object modeling
- `ejs` - Template engine
- `axios` - HTTP client for API calls
- `dotenv` - Environment variable management
- `morgan` - HTTP request logger
- `compression` - Response compression
- `helmet` - Security headers

## **Deployment**

### **Frontend Deployment - Vercel**
- **Platform**: Vercel
- **Domain**: https://ross.coobifl.com
- **Configuration**: `vercel.json`
- **Root Directory**: Set to `frontend/`
- **Deployment Trigger**: Automatic on git push to `main` branch
- **Static Assets**: Served from `frontend/public/` directory
- **Images**: Local product images stored in `frontend/public/images/products/`

**Key Vercel Setup:**
```json
{
  "builds": [
    { "src": "app.js", "use": "@vercel/node" },
    { "src": "public/**", "use": "@vercel/static" }
  ],
  "routes": [
    { "src": "/(.*)", "dest": "/app.js" }
  ]
}
```

### **Backend Deployment - Railway**
- **Platform**: Railway
- **Domain**: https://coobifl-production.up.railway.app
- **Configuration**: `railway.toml`
- **Database**: MongoDB hosted on Railway
- **Deployment Trigger**: Automatic on git push to `main` branch
- **Environment Variables**: Set in Railway dashboard
  - `MONGODB_URI` - Database connection string
  - `WALMART_API_KEY` - Walmart API key
  - `SERPAPI_KEY` - SERPAPI key (if needed)
  - `NODE_ENV` - Production/development mode

**Key Railway Setup:**
```toml
[build]
builder = "nixpacks"
buildCommand = "npm run build"

[deploy]
startCommand = "npm start"
restartPolicyType = "on_failure"
restartPolicyMaxRetries = 10
```

## **Database - MongoDB on Railway**
- **Type**: NoSQL Document Database
- **Hosting**: Railway (managed MongoDB service)
- **Collections**:
  - `products` - Main product collection (129 products)
- **Data**:
  - 16 Amazon products (garlic presses)
  - 113 Walmart products (kitchen tools)
  - All products include Country of Origin (COO) data

## **Version Control**

### **GitHub**
- **Repository**: imman1bs-source/coobifl
- **Main Branch**: `main` (production code)
- **Backup Branch**: `ChristmasGift` (working snapshot)
- **Deployment Flow**:
  1. Push to GitHub `main` branch
  2. Vercel auto-deploys frontend
  3. Railway auto-deploys backend

## **Development Workflow**

### **Local Development**
1. **Backend**: Run `npm start` from root (port 5000)
2. **Frontend**: Served by backend on same port
3. **Database**: Local MongoDB or Railway MongoDB connection

### **Production Deployment**
1. **Commit changes** to git
2. **Push to GitHub** `main` branch
3. **Automatic deployments**:
   - Vercel deploys frontend (~30-60 seconds)
   - Railway deploys backend (~1-2 minutes)

### **Data Management Scripts**
Located in `backend/scripts/`:
- `importProductsToProduction.js` - Import products from JSON to MongoDB
- `replaceAmazonProducts.js` - Replace Amazon products locally
- `replaceAmazonProductsInProduction.js` - Replace Amazon products in production
- `exportProductsToJSON.js` - Export MongoDB data to JSON
- `seedMultipleCategories.js` - Fetch Walmart products from API

## **Key Features Implemented**

1. **Product Search & Display** - 6x6 grid layout with responsive design
2. **Country Filter** - Filter products by Country of Origin
3. **Amazon Affiliate Integration** - Tag: `coobifl-20`
4. **Image Management** - Local images for Amazon, API images for Walmart
5. **Dual Product Sources** - Amazon + Walmart products
6. **Add-Only Import Strategy** - Never overwrites existing products

## **Environment Architecture**

```
User Browser
    ↓
Vercel (Frontend - ross.coobifl.com)
    ↓
Railway (Backend API - coobifl-production.up.railway.app)
    ↓
MongoDB (Database on Railway)
```

## **Monorepo Structure**

Both frontend and backend are in the same repository but deployed to separate services:

```
coobifl/
├── frontend/              # Vercel deployment
│   ├── app.js            # Express app entry
│   ├── vercel.json       # Vercel config
│   ├── public/           # Static assets
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   │       └── products/ # Amazon product images
│   ├── views/            # EJS templates
│   └── routes/           # Frontend routes
│
├── backend/              # Railway deployment
│   ├── src/
│   │   ├── app.js        # Backend Express app
│   │   ├── models/       # Mongoose models
│   │   └── utils/        # API fetchers
│   └── scripts/          # Data management scripts
│
├── package.json          # Root package (Railway uses this)
├── railway.toml          # Railway configuration
└── README.md
```

## **Important URLs**

- **Production Frontend**: https://ross.coobifl.com
- **Production Backend**: https://coobifl-production.up.railway.app
- **GitHub Repository**: https://github.com/imman1bs-source/coobifl
- **Backup Branch**: `ChristmasGift` (stable snapshot)

## **Amazon Affiliate Program**

- **Affiliate Tag**: `coobifl-20`
- **Link Format**: `https://www.amazon.com/dp/{ASIN}?tag=coobifl-20`
- **Status**: Ready to apply for Amazon Associates program
