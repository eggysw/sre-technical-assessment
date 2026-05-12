FROM alpine:3.19

RUN apk add --no-cache nginx php82 php82-fpm supervisor \
    && mkdir -p /run/nginx /var/www/html

COPY index.php /var/www/html/index.php

RUN sed -i 's|listen = 127.0.0.1:9000|listen = 9000|' /etc/php82/php-fpm.d/www.conf

RUN echo 'server { listen 80; root /var/www/html; index index.php; location / { try_files $uri $uri/ /index.php; } location ~ \.php$ { include fastcgi_params; fastcgi_pass 127.0.0.1:9000; fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name; } }' > /etc/nginx/http.d/default.conf

RUN echo -e '[supervisord]\nnodaemon=true\n[program:php-fpm]\ncommand=php-fpm82 -F\n[program:nginx]\ncommand=nginx -g "daemon off;"' > /etc/supervisord.conf

EXPOSE 80

CMD ["supervisord", "-c", "/etc/supervisord.conf"]