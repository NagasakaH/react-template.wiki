```
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout  65;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;

    server {
        listen       80;
        server_name  localhost;
        root   /usr/share/nginx/html;
        index  index.html index.htm;

        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-XSS-Protection "1; mode=block" always;
        add_header X-Content-Type-Options "nosniff" always;

        # Handle requests to root
        location = / {
            try_files /index.html =404;
        }

        # Handle SPA applications in subdirectories
        # Pattern: /app-name/anything -> try files in /app-name/ directory
        location ~ ^/([^/]+)/(.*)$ {
            set $app_name $1;
            set $app_path $2;
            
            # Try the requested file first, then the directory, then fallback to app's index.html
            try_files /$app_name/$app_path /$app_name/$app_path/ /$app_name/index.html =404;
        }

        # Handle SPA applications in subdirectories (root path)
        # Pattern: /app-name -> redirect to /app-name/
        location ~ ^/([^/]+)$ {
            return 301 $scheme://$server_name/$1/;
        }

        # Handle static assets (css, js, images, etc.)
        location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
            try_files $uri =404;
        }

        # Error pages
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/share/nginx/html;
        }
    }
}
```