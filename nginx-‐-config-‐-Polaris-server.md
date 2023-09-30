'''
upstream polaris {
    server 127.0.0.1:5050 fail_timeout=0;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name player.hleaf.xyz; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/player.hleaf.xyz/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/player.hleaf.xyz/privkey.pem; # managed by Certbot
    ssl_trusted_certificate /etc/letsencrypt/live/player.hleaf.xyz/cert.pem;
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains" always;

    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }

    location = /robots.txt {
        alias /tank/robots.txt;
    }

    location / {
        proxy_buffering off;
        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        # proxy_redirect off;
        # proxy_set_header Host $http_host;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_pass http://localhost:5050;
    }
}

server {
    if ($host = player.hleaf.xyz) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name player.hleaf.xyz;
    return 404; # managed by Certbot
}
'''
