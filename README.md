# Garden Insight

**Sovereign Intelligence Advisory** -- advisory services for the agentic enterprise, sovereign intelligence from your data, and general technology needs.

## Overview

Garden Insight is a static website showcasing sovereign AI advisory capabilities. The site features interactive visualizations, presentation decks, and capability overviews.

## Pages

- **Home** (`index.html`) -- Landing page with capability cards and brand overview
- **The Agentic Enterprise** (`pages/agent-swarm.html`) -- Interactive canvas visualization of autonomous agent coordination with 3D globe, orchestration fabric, use-case domain flows, and tool call excursions
- **Sovereign Intelligence Platform** (`presentations/sovereign-intelligence-platform/`) -- 10-slide presentation deck

## Running Locally

No build step required. Serve the root directory with any static file server:

```bash
# Python
python -m http.server 3001

# Node
npx serve -l 3001
```

Then open `http://localhost:3001` in a browser.

## Production Web Server

### Apache

```apache
<VirtualHost *:80>
    ServerName mygardeninsight.com
    DocumentRoot /var/www/gi-website

    <Directory /var/www/gi-website>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    # Cache static assets
    <FilesMatch "\.(png|jpg|svg|css|js|woff2)$">
        Header set Cache-Control "public, max-age=604800"
    </FilesMatch>

    ErrorDocument 404 /index.html
</VirtualHost>
```

### Nginx

```nginx
server {
    listen 80;
    server_name mygardeninsight.com;
    root /var/www/gi-website;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Cache static assets
    location ~* \.(png|jpg|svg|css|js|woff2)$ {
        expires 7d;
        add_header Cache-Control "public, no-transform";
    }
}
```

### IIS (Windows)

Place the site contents in `C:\inetpub\wwwroot\gi-website` and create a new site in IIS Manager pointing to that directory. No special configuration is needed beyond the default static content handler.

## Build (Optional)

A webpack config (`webpack.config.prod.js`) is included for production builds that copy static assets to `dist/`.

```bash
npm install
npx webpack --config webpack.config.prod.js
```

## Tech Stack

- Vanilla HTML, CSS, JavaScript (no frameworks)
- HTML5 Canvas 2D for animations
- Google Fonts: Orbitron + Rajdhani

## License

Copyright 2013-2026 Garden Insight, Inc. All rights reserved.
