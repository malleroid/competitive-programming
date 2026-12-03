FROM ruby:4.0@sha256:34cb94836236c710488cf96895df06baedd934d4b313a164d26854794d5912d9

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop