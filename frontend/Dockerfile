FROM nginx:alpine

RUN rm -rf /usr/share/nginx/html/*

# Menyalin semua file HTML ke dalam direktori root nginx
COPY . /usr/share/nginx/html

# Port default nginx
EXPOSE 80
