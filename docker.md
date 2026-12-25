# รัน handref บนเครื่องของเราเอง (Docker)


## สร้าง Dockerfile

```
cat > Dockerfile <<'EOF'
FROM node:24-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

EOF
```

==========================================
## สร้าง Nginx Configuration

```
cat > nginx.conf <<'EOF'
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    # ส่งไฟล์ .gzip ตามข้อมูลเดิม
    # ไม่เปิด dynamic gzip compression
    gzip off;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

==========================================

##  สร้าง Docker Compose

 ```
cat > compose.yaml <<'EOF'
services:
  handref:
    build:
      context: .
      dockerfile: Dockerfile

    container_name: handref

    ports:
      - "8083:80"

    restart: unless-stopped
EOF
 ```


==========================================
##  Build และ Start

 ```
docker compose up -d --build
 ```
 ==========================================

##  เมื่อ Terminal แสดง INSTALLATION COMPLETE แล้ว เปิด Chrome และเข้า: localhost:8083

ตรวจสอบว่า HandRef ทำงานอยู่หรือไม่
```
docker ps
```

อย่าลืมเปลี่ยน ~/Downloads/handref-docker ให้เป็น path ที่ตรงกับที่ save ในเครื่องด้วย

เปิด HandRef อีกครั้ง
```
dcd ~/Downloads/handref-docker
docker compose up -d
```

หยุด HandRef
```
cd ~/Downloads/handref-docker
docker compose down
```

รีสตาร์ต HandRef
```
cd ~/Downloads/handref-docker
docker compose restart
```

ดู Log เมื่อเกิดปัญหา
```
cd ~/Downloads/handref-docker
docker compose logs -f
```

อัปเดต HandRef เป็นเวอร์ชันล่าสุดจาก GitHub
```
cd ~/Downloads/handref-docker
git pull --ff-only
docker compose up -d --build
```

ตรวจสอบช่องโหว่ของ Dependencies
```
cd ~/Downloads/handref-docker
npm audit
```

 




