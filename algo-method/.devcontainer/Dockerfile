FROM ruby:3.4@sha256:c06fcd0ae2ea3125d5dd9f4456f6d09afecaa44fccef3c57ee1ac6912165232e

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop