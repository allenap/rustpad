FROM rust:bookworm

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

ADD https://wasm-bindgen.github.io/wasm-pack/installer/init.sh /bootstrap/wasm-pack.sh
RUN sh /bootstrap/wasm-pack.sh
ADD https://fnm.vercel.app/install /bootstrap/fnm.sh
RUN bash /bootstrap/fnm.sh --install-dir /usr/local/bin --skip-shell
RUN rm -rf /bootstrap

RUN fnm install 24

# `devcontainer` support overrides `PATH` :facepalm: (for example, in Zed, see
# https://github.com/zed-industries/zed/issues/53529), so we need to repair that
# damage.
RUN printf '\n# Fix damage done by devcontainer.\n' >> ~/.bashrc
RUN printf 'export "PATH=${CARGO_HOME}/bin:${PATH}"\n' >> ~/.bashrc
RUN printf 'source <(fnm env) && fnm use 24\n' >> ~/.bashrc

# End.
