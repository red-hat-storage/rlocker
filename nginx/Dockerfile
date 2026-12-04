#WARNING, DO NOT BUILD THE IMAGE WITHOUT RUNNING python manage.py collectstatic --noinput!
FROM nginx/nginx-unprivileged:1.31.10
USER root
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
RUN rm -rf /static
RUN mkdir /static
COPY ./static/ /static/
RUN mkdir etc/nginx/templates
COPY ./default.conf.template etc/nginx/templates/
USER nginx
EXPOSE 8080
