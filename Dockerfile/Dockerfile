FROM ubuntu:22.04
RUN apt-get update && apt-get install -y icecast2 && rm -rf /etc/icecast2/icecast.xml && mkdir -p /var/log/icecast2 /var/run/icecast2 && chown -R icecast2:icecast /var/log/icecast2 /var/run/icecast2 /etc/icecast2
COPY Dockerfile/icecast.xml/icecast.xml /etc/icecast2/icecast.xml
RUN chown icecast2:icecast /etc/icecast2/icecast.xml
USER icecast2
ENV PORT=8000
CMD sh -c "sed -i \"s|<port>8000</port>|<port>${PORT:-8000}</port>|\" /etc/icecast2/icecast.xml && exec icecast2 -c /etc/icecast2/icecast.xml -n"
