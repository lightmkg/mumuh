# 🦅 mumuh

پنل ساده و سبک VLESS (WebSocket + TLS).

## اجرا با Docker
    docker build -t mumuh .
    docker run -d -p 8080:8080 -v mumuh-data:/data -e ADMIN_PASSWORD=YOUR_STRONG_PASSWORD mumuh

سپس آدرس `http://SERVER:8080/login` را باز کنید. برای TLS باید یک دامنه یا reverse proxy روی پورت 443 جلوی پنل باشد.
