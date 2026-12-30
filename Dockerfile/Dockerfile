FROM ubuntu:22.04
RUN apt-get update && apt-get install -y icecast2 && rm -rf /etc/icecast2/icecast.xml && mkdir -p /var/log/icecast2 /var/run/icecast2 && chown -R icecast2:icecast /var/log/icecast2 /var/run/icecast2
COPY icecast.xml/icecast.xml /etc/icecast2/icecast.xml
EXPOSE 8000
CMD ["icecast", "-c", "/etc/icecast2/icecast.xml"]
