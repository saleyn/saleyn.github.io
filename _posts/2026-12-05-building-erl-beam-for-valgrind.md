---
layout: post
title: "Building Erlang VM with valgrind support"
date: 2026-08-14
tags: [erlang, elixir, beam, otp, valgrind, callgrind]
---

## Building Erlang BEAM with `valgrind` support

If you try to run valgrind on the BEAM VM (`beam.smp`) you would likely get
a runtime [assertion](https://github.com/erlang/otp/issues/12347#issuecomment-7444779380).

In order to solve this issue, use the following method:

```bash
# Clone OTP and pin it to the version you have installed (29.1.3)
git clone https://github.com/erlang/otp.git ~/tmp/otp
cd ~/tmp/otp
git checkout OTP-29.1.3        # check the tag exists with: git tag -l 'OTP-29.1.3'

# Generate configure scripts and configure
./otp_build configure

# Build the valgrind type
make -j"$(nproc)" TYPE=valgrind
```

Then run it through the source-tree wrapper, which the HOWTO says is needed for valgrind output:

```bash
bin/cerl -valgrind
```
