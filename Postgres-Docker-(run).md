docker run -p 80:80 --name pgadmin \
    -e 'PGADMIN_DEFAULT_EMAIL=mail@mail.com' \
    -e 'PGADMIN_DEFAULT_PASSWORD=Password' \
    -d dpage/pgadmin4