ARG PYTHON_VERSION=latest
FROM python:$PYTHON_VERSION AS builder

ARG PYLUCENE_VERSION=10.3.0

RUN apt-get update \
    && apt-get install -y default-jdk-headless
RUN pip install build setuptools

# JCC's setup.py only uses modern JDK lib when 'temurin' is in JCC_JDK
RUN ln -s default-java /usr/lib/jvm/temurin

WORKDIR /usr/src/pylucene
RUN curl -fsSL https://dist.apache.org/repos/dist/dev/lucene/pylucene/10.6.1-rc1/pylucene-10.6.1-src.tar.gz \
    | tar -xz --strip-components=1
RUN cd jcc \
    && NO_SHARED=1 JCC_JDK=/usr/lib/jvm/temurin python -m build -nw \
    && pip install dist/*.whl
RUN make all JCC='python -m jcc' PYTHON=python NUM_FILES=16 MODERN_PACKAGING=true

FROM python:$PYTHON_VERSION

RUN apt-get update \
    && apt-get install -y --no-install-recommends default-jre-headless

RUN ln -s default-java /usr/lib/jvm/temurin

COPY --from=builder /usr/local/lib /usr/local/lib
