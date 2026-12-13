# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM ghcr.io/astral-sh/uv:0.13.15@sha256:9e1afff0fa28872489c48436636abdb8b81f1a7cb4ad2052e73cb28b834f0027 AS uv
FROM python:3.14.11-alpine3.25@sha256:fc403c2c50f4565c87acd31ec1c134cd3bbd7819a35f3018307515d7ed1f6c86 AS python-base

FROM python-base AS build
COPY --from=uv /uv /usr/local/bin/uv
ENV UV_PYTHON_DOWNLOADS=never UV_LINK_MODE=copy
WORKDIR /opt/tv-guides
COPY --from=tv-guides-source . .
RUN --mount=type=cache,target=/root/.cache/uv uv sync --python /usr/local/bin/python --locked --no-dev --no-editable
ARG VERSION
RUN VERSION="$VERSION" .venv/bin/python -c 'import importlib.metadata, os; assert importlib.metadata.version("tv-guides") == os.environ["VERSION"].removeprefix("v")'

FROM python-base AS runtime
RUN /usr/local/bin/python -m pip uninstall --yes --root-user-action=ignore pip \
    && ! command -v pip
RUN addgroup -g 1000 tvguides && adduser -D -u 1000 -G tvguides tvguides \
    && mkdir -p /data && chown 1000:1000 /data && chmod 0700 /data
ENV PATH="/opt/tv-guides/.venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
    TV_GUIDES_WORK_DIR=/data
WORKDIR /opt/tv-guides
COPY --from=build /opt/tv-guides/.venv .venv
COPY --from=tv-guides-source LICENSE /usr/share/tv-guides/LICENSE
COPY --from=tv-guides-source .source-revision /usr/share/tv-guides/source-revision
COPY --chmod=0755 entrypoint.sh /usr/local/bin/entrypoint.sh
ARG VERSION
RUN test -n "$VERSION" && printf '%s\n' "$VERSION" > /usr/share/tv-guides/source-tag
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["run"]
