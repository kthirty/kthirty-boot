# syntax=docker/dockerfile:1
# 后端镜像：多阶段构建，Maven 编译 + JRE 运行
# 由 GitHub Actions 调用，服务器不参与构建

FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY . .
RUN mvn -B -q clean package -DskipTests -pl kthirty-starter -am \
    && cp kthirty-starter/target/kthirty-starter.jar /app.jar

FROM eclipse-temurin:17-jre-jammy
LABEL org.opencontainers.image.source="https://github.com/kthirty/kthirty-boot"

ENV TZ=Asia/Shanghai \
    LANG=C.UTF-8 \
    SPRING_PROFILES_ACTIVE=prod \
    JAVA_OPTS="-XX:MaxRAMPercentage=70 -XX:InitialRAMPercentage=40 -XX:+UseG1GC -XX:+ExitOnOutOfMemoryError -Djava.security.egd=file:/dev/./urandom -Duser.timezone=Asia/Shanghai" \
    LOG_HOME=/var/log/kthirty/STARTER

RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && groupadd -g 1000 kthirty \
    && useradd -u 1000 -g kthirty -m -s /bin/bash kthirty \
    && mkdir -p /app/data/oos /app/logs /var/log/kthirty/STARTER \
    && chown -R kthirty:kthirty /app /var/log/kthirty

WORKDIR /app
COPY --from=builder --chown=kthirty:kthirty /app.jar /app/app.jar

USER kthirty
EXPOSE 9001

HEALTHCHECK --interval=30s --timeout=5s --start-period=120s --retries=3 \
    CMD curl -fsS http://127.0.0.1:9001/actuator/health || exit 1

ENTRYPOINT ["sh","-c","exec java $JAVA_OPTS -jar /app/app.jar $JAVA_ARGS"]
