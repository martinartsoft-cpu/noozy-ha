# Ubuntu, ne Alpine: SQLite potřebuje glibc.
ARG BUILD_FROM
FROM eclipse-temurin:21-jre

ENV LANG=C.UTF-8 \
    NOOZY_WATCHER_DATA=/data \
    NOOZY_WATCHER_PORT=8765 \
    JAVA_OPTS="-Xmx256m -XX:+UseSerialGC -Djava.awt.headless=true --enable-native-access=ALL-UNNAMED"

COPY app /opt/noozy-watcher

CMD ["sh", "/opt/noozy-watcher/bin/noozy-watcher"]
