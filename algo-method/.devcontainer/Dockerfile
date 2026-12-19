FROM ruby:3.4@sha256:a5f3e9d21619636c156ff807593d73c7d9ca52386f1624f5989bd3bb550144de

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop