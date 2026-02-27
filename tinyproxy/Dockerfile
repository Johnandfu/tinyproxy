# tinyproxy Docker
FROM alpine:latest

RUN apk add --no-cache tinyproxy \
    && mkdir -p /etc/tinyproxy

# 默认配置文件
COPY tinyproxy.conf /etc/tinyproxy/tinyproxy.conf

EXPOSE 8999

CMD ["tinyproxy", "-d", "-c", "/etc/tinyproxy/tinyproxy.conf"]