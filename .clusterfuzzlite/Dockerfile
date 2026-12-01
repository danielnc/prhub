# The OSS-Fuzz Rust builder (nightly Rust and cargo-fuzz included), pinned by digest; Dependabot keeps it current.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:354cda6dc7148d929573b70399280ca2ae7768ddd1cf9b6bca4872e5e361ec2d
COPY . $SRC/prhub
WORKDIR $SRC/prhub
COPY .clusterfuzzlite/build.sh $SRC/
