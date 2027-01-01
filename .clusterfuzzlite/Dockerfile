# The OSS-Fuzz Rust builder (nightly Rust and cargo-fuzz included), pinned by digest; Dependabot keeps it current.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:b8b9f2da8f7e1a987ab1360e952c0a15caf63e028aa5603a6c335acce298a406
COPY . $SRC/prhub
WORKDIR $SRC/prhub
COPY .clusterfuzzlite/build.sh $SRC/
