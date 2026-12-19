FROM ruby:4.0@sha256:4256cd0605f3e7447598184c0b8a3e142ab1e40be8ea93baea61b1e694138055

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop