FROM nginx:alpine
# nginx image fills ${BACKEND_HOST} from the environment at start; ECS sets it to 127.0.0.1
ENV BACKEND_HOST=backend
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY index.html /usr/share/nginx/html/index.html
COPY img /usr/share/nginx/html/img
