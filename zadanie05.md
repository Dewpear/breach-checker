PS C:\Users\Marek\Desktop\Marek Giernacki\breach-checker> docker compose up -d --build
[+] Building 1.7s (23/23) FINISHED
 => [internal] load local bake definitions                                                                                                                                      0.0s
 => => reading from stdin 1.13kB                                                                                                                                                0.0s
 => [backend internal] load build definition from Dockerfile                                                                                                                    0.0s
 => => transferring dockerfile: 200B                                                                                                                                            0.0s
 => [frontend internal] load build definition from Dockerfile                                                                                                                   0.0s
 => => transferring dockerfile: 327B                                                                                                                                            0.0s
 => [backend internal] load metadata for docker.io/library/python:3.12-slim                                                                                                     0.6s
 => [frontend internal] load metadata for docker.io/library/nginx:alpine                                                                                                        0.6s
 => [frontend internal] load .dockerignore                                                                                                                                      0.0s
 => => transferring context: 66B                                                                                                                                                0.0s
 => [backend internal] load .dockerignore                                                                                                                                       0.0s
 => => transferring context: 78B                                                                                                                                                0.0s
 => [frontend 1/5] FROM docker.io/library/nginx:alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae                                                  0.1s
 => => resolve docker.io/library/nginx:alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae                                                           0.1s
 => [frontend internal] load build context                                                                                                                                      0.0s
 => => transferring context: 120B                                                                                                                                               0.0s
 => [backend 1/5] FROM docker.io/library/python:3.12-slim@sha256:191083cdf6c7bda8c76158983163ead5d5cf7b77cf3033e805bb0f5296f51b4b                                               0.1s
 => => resolve docker.io/library/python:3.12-slim@sha256:191083cdf6c7bda8c76158983163ead5d5cf7b77cf3033e805bb0f5296f51b4b                                                       0.1s
 => [backend internal] load build context                                                                                                                                       0.0s
 => => transferring context: 63B                                                                                                                                                0.0s
 => CACHED [frontend 2/5] RUN apk add --no-cache nodejs npm && npm install -g htmlhint                                                                                          0.0s
 => CACHED [frontend 3/5] COPY index.html style.css script.js /usr/share/nginx/html/                                                                                            0.0s
 => CACHED [frontend 4/5] COPY nginx.conf /etc/nginx/conf.d/default.conf                                                                                                        0.0s
 => CACHED [frontend 5/5] RUN htmlhint /usr/share/nginx/html/index.html                                                                                                         0.0s
 => CACHED [backend 2/5] WORKDIR /app                                                                                                                                           0.0s
 => CACHED [backend 3/5] COPY requirements.txt .                                                                                                                                0.0s
 => CACHED [backend 4/5] RUN pip install --no-cache-dir -r requirements.txt                                                                                                     0.0s
 => CACHED [backend 5/5] COPY app.py .                                                                                                                                          0.0s
 => [frontend] exporting to image                                                                                                                                               0.2s
 => => exporting layers                                                                                                                                                         0.0s
 => => exporting manifest sha256:c02f827a6fcab29df7dc9027fc5de8056f0c9a27ee869deac22cf74848b18091                                                                               0.0s
 => => exporting config sha256:3f5a4b41edceb0fdf63bbeb93c49967817ff34df9986611119af2293c8537134                                                                                 0.0s
 => => exporting attestation manifest sha256:3f5418773ca3c2158d52142888f5fc53506133a708d611374fc579ae96ec0f80                                                                   0.1s
 => => exporting manifest list sha256:116a1cfa79e94a6cb57c419a5e19a04e79c6b58312425607ef3016d3fad1e5b5                                                                          0.0s
 => => naming to docker.io/library/breach-checker-frontend:latest                                                                                                               0.0s
 => => unpacking to docker.io/library/breach-checker-frontend:latest                                                                                                            0.0s
 => [backend] exporting to image                                                                                                                                                0.2s
 => => exporting layers                                                                                                                                                         0.0s
 => => exporting manifest sha256:8bc16258eb3818945c0f38fd51acc770cb3a83227c38e57c7fb6047d09a6fdce                                                                               0.0s
 => => exporting config sha256:48d4dbe22c18b08943acdd36b50bc1fb74cc72adf87de2b293a184ab6549d825                                                                                 0.0s
 => => exporting attestation manifest sha256:5036964a6aaf23f53d519c8fd8d17f34cac721dd705894a88f8f2a985c7efd4e                                                                   0.1s
 => => exporting manifest list sha256:95fbf74c244ab15c03bb2b2fce19210f5b734651201bfce2080cde205a6bd997                                                                          0.0s
 => => naming to docker.io/library/breach-checker-backend:latest                                                                                                                0.0s
 => => unpacking to docker.io/library/breach-checker-backend:latest                                                                                                             0.0s
 => [frontend] resolving provenance for metadata file                                                                                                                           0.0s
 => [backend] resolving provenance for metadata file                                                                                                                            0.0s
[+] up 5/5
 ✔ Image breach-checker-backend        Built                                                                                                                                     2.0s
 ✔ Image breach-checker-frontend       Built                                                                                                                                     2.0s
 ✔ Container breach-checker-db-1       Healthy                                                                                                                                   0.5s
 ✔ Container breach-checker-backend-1  Healthy                                                                                                                                   1.0s
 ✔ Container breach-checker-frontend-1 Started        






 Trwalosc bazy

 po INSERT
 '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

Po down up
'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}

Po down -v up
'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}