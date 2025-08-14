FROM mysql:8.0

ENV MYSQL_DATABASE=service_db
ENV MYSQL_USER=testuser 
ENV MYSQL_ROOT_PASSWORD=rootpassword
ENV MYSQL_PASSWORD=test123

COPY ./init_db.sql /tmp

CMD [ "mysqld", "--init-file=/tmp/init_db.sql" ]