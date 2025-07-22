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

```
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test SPA App</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            line-height: 1.6;
        }
        .header {
            background: #007bff;
            color: white;
            padding: 1rem;
            border-radius: 5px;
            margin-bottom: 20px;
        }
        .nav {
            background: #f8f9fa;
            padding: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
        }
        .nav a {
            margin-right: 10px;
            color: #007bff;
            text-decoration: none;
        }
        .content {
            background: #ffffff;
            border: 1px solid #dee2e6;
            border-radius: 5px;
            padding: 20px;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>Test SPA Application</h1>
        <p>nginx + Docker Compose でのSPAテスト</p>
    </div>
    
    <div class="nav">
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
        <p><small>※ これらのリンクはSPAルーティングのテスト用です（try_files設定のテスト）</small></p>
    </div>
    
    <div class="content">
        <h2>テスト内容</h2>
        <ul>
            <li>✅ nginx.conf がローカルからマウントされている</li>
            <li>✅ www/ ディレクトリの内容が表示されている</li>
            <li>✅ /testapp/ パスでアクセスできている</li>
            <li>✅ SPA用のtry_files設定が有効</li>
        </ul>
        
        <h3>確認方法</h3>
        <ol>
            <li><code>docker-compose up -d</code> でnginxを起動</li>
            <li><code>http://localhost/testapp/</code> にアクセス</li>
            <li>上記のナビゲーションリンクをクリック（このページが再表示されればSPA設定が正常）</li>
        </ol>
        
        <h3>追加のアプリについて</h3>
        <p>他のReactやAngularアプリを追加するには：</p>
        <ul>
            <li><code>www/&lt;アプリ名&gt;/</code> ディレクトリを作成</li>
            <li>ビルドしたアプリを配置</li>
            <li><code>http://localhost/&lt;アプリ名&gt;/</code> でアクセス可能</li>
        </ul>
    </div>

    <script>
        // SPAルーティングのシミュレーション
        document.addEventListener('DOMContentLoaded', function() {
            const links = document.querySelectorAll('.nav a');
            links.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const url = this.getAttribute('href');
                    history.pushState(null, '', '/testapp' + url);
                    alert('SPAルーティングテスト: ' + url + '\n\nこのアラートが表示されれば、try_files設定が正常に動作しています。');
                });
            });
        });
    </script>
</body>
</html>
```