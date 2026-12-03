FROM ruby:3.4@sha256:673a0932dd2fbdc2cb2455c47ff32d790cefce258ee7de9a395198e70fbd8c2e

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop