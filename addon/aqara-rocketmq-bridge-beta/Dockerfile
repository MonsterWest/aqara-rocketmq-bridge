# Built on the Home Assistant machine from this fork's own source.
#
# The author's ready-built image (1.2.0-beta.4) drops messages it cannot parse.
# This build includes the raw_message relay, which is not in a published image yet.
# When the author publishes a version with it, go back to that image and delete this file.
#
# The base image and build steps are the author's (addon/aqara-rocketmq-bridge/Dockerfile);
# the only difference is that the source is fetched from the fork at one fixed commit,
# because Home Assistant builds an app from this folder alone.

FROM ghcr.io/home-assistant/amd64-base-debian:bookworm AS build

ARG BRIDGE_REPO=https://github.com/MonsterWest/aqara-rocketmq-bridge
ARG BRIDGE_COMMIT=865f629bcfd1e81a9c55b7772ee9f40068673608

RUN apt-get update \
    && apt-get install -y --no-install-recommends maven openjdk-17-jdk ca-certificates git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
RUN git init -q . \
    && git remote add origin "${BRIDGE_REPO}" \
    && git fetch -q --depth 1 origin "${BRIDGE_COMMIT}" \
    && git checkout -q FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "${BRIDGE_COMMIT}"
RUN mvn -f service/pom.xml -B clean package -DskipTests

FROM ghcr.io/home-assistant/amd64-base-debian:bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends openjdk-17-jre-headless bash jq curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=build /workspace/service/target/aqara-rocketmq-bridge-0.1.0-SNAPSHOT.jar /app/bridge.jar
COPY run.sh /run.sh

RUN chmod a+x /run.sh

CMD ["/run.sh"]
