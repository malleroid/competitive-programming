FROM ruby:3.4@sha256:f27392919e908fcde59839b4d2f126e520a27a27318266d58c332d4e6c59bdef

RUN apt update \
    && apt upgrade -y \
    && apt install -y build-essential libpq-dev \
    && gem install solargraph \
    && gem install rubocop