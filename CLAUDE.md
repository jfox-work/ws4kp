# CLAUDE.md - WeatherStar 4000+ (ws4kp)

This file provides guidance for AI assistants working with this codebase.

## Project Overview

WeatherStar 4000+ is a nostalgic recreation of The Weather Channel's 90s-era local forecast display. It fetches weather data from NOAA's Weather API (api.weather.gov) and renders it in the classic WeatherStar 4000 style using modern web technologies.

**Live site:** https://weatherstar.netbymatt.com

**Key constraints:**
- USA-only due to dependency on NOAA's Weather API
- Browser-based rendering with optional Node.js caching proxy
- No external runtime dependencies beyond the weather APIs

## Technology Stack

- **Runtime:** Node.js 24+ (ES Modules)
- **Server:** Express 5.x with EJS templates
- **Frontend:** Vanilla JavaScript (ES6 modules), no frameworks
- **Styling:** SCSS compiled with Dart Sass
- **Build:** Gulp 5.x + Webpack for bundling
- **Linting:** ESLint 9.x with airbnb-base config
- **Docker:** Multi-stage builds for both static (nginx) and server deployments

## Directory Structure

```
ws4kp/
├── index.mjs              # Express server entry point
├── package.json           # Dependencies and npm scripts
├── gulpfile.mjs           # Build system entry (delegates to gulp/)
├── eslint.config.mjs      # ESLint flat config
├── nginx.conf             # Nginx config for static Docker deployment
├── Dockerfile             # Static deployment (nginx)
├── Dockerfile.server      # Server deployment (Node.js + caching proxy)
│
├── server/                # Frontend assets served to browser
│   ├── scripts/
│   │   ├── index.mjs      # Main frontend entry point
│   │   ├── modules/       # Weather display modules
│   │   │   ├── weatherdisplay.mjs  # Base class for all displays
│   │   │   ├── currentweather.mjs  # Current conditions display
│   │   │   ├── radar.mjs           # Radar display
│   │   │   ├── navigation.mjs      # Display navigation controller
│   │   │   ├── settings.mjs        # User settings management
│   │   │   ├── utils/              # Utility functions
│   │   │   └── icons/              # Weather icon mappings
│   │   └── vendor/        # Third-party libraries (auto-generated)
│   ├── styles/
│   │   └── scss/          # SCSS source files
│   ├── images/            # Weather icons, backgrounds, UI elements
│   ├── fonts/             # Star4000 custom fonts
│   └── music/             # Background music (mp3 files)
│
├── proxy/                 # Server-side caching proxy
│   ├── cache.mjs          # HTTP cache with TTL, ETags, deduplication
│   └── handlers.mjs       # Proxy route handlers for weather APIs
│
├── src/                   # Server-side utilities
│   ├── overrides.mjs      # Environment variable overrides
│   ├── playlist.mjs       # Music playlist endpoint
│   └── playlist-reader.mjs
│
├── gulp/                  # Build tasks
│   ├── publish-frontend.mjs  # Build and deploy tasks
│   └── update-vendor.mjs     # Vendor library updater
│
├── datagenerators/        # Data generation scripts
│   ├── output/            # Generated JSON data files
│   │   ├── stations.json
│   │   ├── travelcities.json
│   │   └── regionalcities.json
│   └── *.mjs              # Generator scripts
│
├── views/                 # EJS templates
│   ├── index.ejs          # Main HTML template
│   └── partials/
│
├── tests/                 # Integration tests (Puppeteer-based)
│   ├── index.mjs          # Test runner
│   └── locations.json     # Test locations
│
└── dist/                  # Build output (gitignored except readme.txt)
```

## Development Commands

```bash
# Install dependencies
npm install

# Development mode (individual JS files, live server)
npm start

# Development mode without proxy caching
STATIC=1 npm start

# Production build
npm run build

# Production mode (minified bundles)
DIST=1 npm start

# Production mode without proxy (simulates static deployment)
STATIC=1 DIST=1 npm start

# Linting
npm run lint           # Lint main source files
npm run lint:fix       # Auto-fix lint issues
npm run lintall        # Lint all files including generators/tests
npm run lintall:fix    # Auto-fix all files

# Build SCSS only
npm run build:css
```

## Code Style Conventions

The project uses ESLint with airbnb-base and these customizations:

- **Indentation:** Tabs (not spaces)
- **Max line length:** No limit enforced
- **File extensions:** Always use `.mjs` for ES modules, `.json` for data
- **Import extensions:** Always include `.mjs` and `.json` extensions in imports
- **Console statements:** Allowed (used for logging)
- **Unused variables:** Must prefix with `_` (e.g., `_unusedParam`)

**Example import:**
```javascript
import { someFunction } from './utils/helper.mjs';
import data from '../data/config.json';
```

## Architecture Patterns

### WeatherDisplay Base Class

All weather displays extend `WeatherDisplay` (`server/scripts/modules/weatherdisplay.mjs`):

```javascript
class MyDisplay extends WeatherDisplay {
    constructor(navId, elemId) {
        super(navId, elemId, 'Display Name', true); // true = enabled by default
        // Configure timing
        this.timing.totalScreens = 3;
        this.timing.baseDelay = 9000; // ms
    }

    async getData(weatherParameters) {
        if (!super.getData(weatherParameters)) return;
        // Fetch and process data
        this.data = await fetchData();
        this.setStatus(STATUS.loaded);
    }

    async drawCanvas() {
        super.drawCanvas();
        // Render display
    }
}
```

### Navigation IDs

Displays are ordered by `navId` (defined in each display's constructor). Lower numbers appear earlier in the rotation.

### Status System

Displays use a status system for loading states:
- `STATUS.loading` - Fetching data
- `STATUS.loaded` - Data ready
- `STATUS.failed` - Data fetch failed
- `STATUS.disabled` - Display disabled by user
- `STATUS.retrying` - Retrying failed request

### Proxy Caching

The server mode includes an HTTP cache (`proxy/cache.mjs`) that:
- Respects `Cache-Control` headers (s-maxage, max-age)
- Uses heuristic caching based on `Last-Modified`
- Deduplicates in-flight requests
- Supports conditional requests (ETags, If-Modified-Since)

## Environment Variables

### Query String Defaults (prefix: `WSQS_`)

Configure default display settings via environment variables:
```bash
WSQS_latLonQuery="Orlando International Airport"
WSQS_hazards_checkbox=false
WSQS_current_weather_checkbox=true
```

### Overrides (prefix: `OVERRIDE_`)

```bash
OVERRIDE_RADAR_HOST=mesonet.agron.iastate.edu  # Custom radar tile host
OVERRIDE_VERSION=1.2.3                          # Version override
```

### Server Configuration

```bash
WS4KP_PORT=8080    # Server port (default: 8080)
STATIC=1           # Disable caching proxy (serve static files only)
DIST=1             # Serve minified bundles from dist/
```

### AWS Deployment (optional)

```bash
BUCKET=my-s3-bucket
BUCKET_PREVIEW=my-preview-bucket
DISTRIBUTION_ID=cloudfront-id
DISTRIBUTION_ID_PREVIEW=preview-cloudfront-id
```

## Build System

Gulp tasks (`gulp/publish-frontend.mjs`):

- **buildDist** - Full production build:
  - Clean dist/
  - Webpack bundle (`ws.min.js`)
  - Vendor bundle (`vendor.min.js`)
  - SCSS compilation (`main.min.css`)
  - HTML minification
  - Copy static assets
  - Generate playlist.json

- **publishFrontend** - Build + deploy to S3 + CloudFront invalidation
- **stageFrontend** - Build + deploy to preview environment

## Testing

Tests use Puppeteer to load forecasts for multiple locations and check for errors:

```bash
# Start the server first
npm start

# In another terminal, run tests
cd tests && npm install && node index.mjs
```

Tests check:
- Missing icons
- Locations without required data
- Console errors during forecast loading

## Docker Deployments

### Static Deployment (nginx)
```bash
docker build -t ws4kp .
docker run -p 8080:8080 ws4kp
```

### Server Deployment (Node.js with caching)
```bash
docker build -f Dockerfile.server -t ws4kp-server .
docker run -p 8080:8080 ws4kp-server
```

### Custom Music
```bash
# Static deployment
docker run -p 8080:8080 -v /path/to/music:/usr/share/nginx/html/music ws4kp

# Server deployment
docker run -p 8080:8080 -v /path/to/music:/app/server/music ws4kp-server
```

## Key Files to Understand

| File | Purpose |
|------|---------|
| `index.mjs` | Express server, routing, proxy setup |
| `server/scripts/index.mjs` | Frontend initialization, geocoding |
| `server/scripts/modules/navigation.mjs` | Display rotation controller |
| `server/scripts/modules/weatherdisplay.mjs` | Base class for displays |
| `proxy/cache.mjs` | HTTP caching implementation |
| `gulp/publish-frontend.mjs` | Build and deployment tasks |
| `views/index.ejs` | Main HTML template |

## Common Tasks

### Adding a New Weather Display

1. Create `server/scripts/modules/mydisplay.mjs` extending `WeatherDisplay`
2. Add SCSS in `server/styles/scss/_mydisplay.scss`
3. Import SCSS in `server/styles/scss/ws.scss`
4. Add HTML template in `views/index.ejs`
5. Import and register in display array (see existing displays for pattern)
6. Add to `mjsSources` array in `gulp/publish-frontend.mjs`

### Modifying API Proxy Behavior

Edit `proxy/handlers.mjs` for route-specific changes or `proxy/cache.mjs` for caching logic.

### Updating Vendor Libraries

```bash
npx gulp updateVendor
```

This copies libraries from node_modules to `server/scripts/vendor/auto/`.

## Customization Hook

Users can customize their fork via `server/scripts/custom.js` (gitignored). Copy from `server/scripts/custom.sample.js` to activate.

## External APIs Used

- **Weather.gov API** - Forecasts, alerts, observations
- **ArcGIS Geocoder** - Location search/autocomplete
- **Iowa State Mesonet** - Radar tile images
- **NOAA SPC** - Severe weather outlooks
- **radar.weather.gov** - Additional radar data

## Notes for AI Assistants

1. **Always use `.mjs` extension** for JavaScript files and include it in imports
2. **Use tabs for indentation** (not spaces)
3. **Prefix unused variables with `_`** to pass linting
4. **Test with `npm run lint`** before committing
5. **The frontend has no build step in dev mode** - changes to `server/scripts/` are immediate
6. **SCSS changes require** `npm run build:css` or full `npm run build`
7. **Data files in `datagenerators/output/`** are committed and should not be regenerated casually
8. **The `dist/` folder is gitignored** except for `readme.txt`
9. **Custom music files are gitignored** - only `server/music/default/` is tracked
