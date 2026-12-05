FROM ruby:4.0@sha256:63ac916fb61cbd51068592f17fd6cbd9fb0d352457cf5f9a2510c5184fc519de

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop