# Getting Started

Selium comprises a client library and a server binary. In order to use Selium, there are 3 basic
steps:
1. [Optional] Create a signed TLS certificate for your server
2. Run the server binary
3. Integrate the client library into your project

## Step 1 - TLS Certificate

For now, we'll ask the server to generate its own TLS certificate, so we can skip this step.

**This shortcut should only be used in development.**

## Step 2 - Start the Selium Server

The Selium server allows us to exchange messages between clients. For this example we'll grab a
copy from [crates.io](https://crates.io/crates/selium-server).

> For production deployments you can also download prebuilt binaries from
> [GitHub](https://github.com/orgs/seliumlabs/packages?repo_name=selium).

Let's start a new server with a self-signed TLS certificate. Open a new terminal, then run the
following commands:

```bash
# Install Selium server
$ cargo install selium-server
# Run the server
$ selium-server --bind-addr=127.0.0.1:7001 --self-signed
```

After running `selium-server`, you should see output similar to this:

```
Warning! Using a self-signed certificate does not protect from
        person-in-the-middle attacks.
Your self-signed certificate public key is:
-----BEGIN CERTIFICATE-----
MIIBXTCCAQSgAwIBAgIUSgoESkiTRRPiNgsqu02IRHSwR2IwCgYIKoZIzj0EAwIw
ITEfMB0GA1UEAwwWcmNnZW4gc2VsZiBzaWduZWQgY2VydDAgFw03NTAxMDEwMDAw
MDBaGA80MDk2MDEwMTAwMDAwMFowITEfMB0GA1UEAwwWcmNnZW4gc2VsZiBzaWdu
ZWQgY2VydDBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABLj1hnnkFQh5R7ja2+mw
AkcfXJk2r1gHGRUX2uMsFQPg2028VcFUx3e6tOMpf1JmcYj+QEwcgh5C9fR1DMge
dtqjGDAWMBQGA1UdEQQNMAuCCWxvY2FsaG9zdDAKBggqhkjOPQQDAgNHADBEAiBL
baHtBfjD2cZH2mzvSAFjonPkLkMuVsl6OGhE4qTX4AIgGDp+kPGEt6A6KCU4W3H1
rVzdei/NV6RNMVO2U5Y6FaI=
-----END CERTIFICATE-----
```

Note your server's self-signed public key, as we'll need to copy it in the next step.

## Step 3 - Implement the Selium Client

Selium Client is a composable library API for the Selium Server. Let's have a look at a minimal
example:

```rust
use futures::SinkExt;
use selium::{codecs::StringCodec, prelude::*};
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let connection = selium::client()
        .with_certificate_authority("certs/server.crt")? // your Selium server's cert
        .connect("127.0.0.1:7001") // your Selium server's address
        .await?;

    let mut publisher = connection
        .publisher("/some/topic") // choose a topic to group similar messages together
        .with_encoder(StringCodec) // allows you to exchange string messages between clients
        .open() // opens a new stream for sending data
        .await?;

    let mut subscriber = connection
        .subscriber("/some/topic") // subscribe to the publisher's topic
        .with_decoder(StringCodec) // use the same codec as the publisher
        .open() // opens a new stream for receiving data
        .await?;

    // Send a message and close the publisher
    publisher.send("Hello, world!").await?;
    publisher.finish().await?;

    // Receive the message
    if let Some(Ok(message)) = subscriber.next().await {
        println!("Received message: {message}");
    }

    Ok(())
}
```

There's a lot to take in here, but for the moment let's just get this baby running!

```bash
# Create a new Cargo project
$ cargo new --bin hello-selium

# Move into our project
$ cd hello-selium

# Add the crate dependencies
$ cargo add futures
$ cargo add selium
$ cargo add -F macros,rt-multi-thread tokio

# Create a new directory to hold the server certificate
$ mkdir certs
```

Now copy and paste the code above into `hello-selium/src/main.rs`.

Finally, copy the server certificate from Step 2 (including the "BEGIN CERTIFICATE" and "END
CERTIFICATE" lines) into `certs/server.crt`.

Now let's execute the project and start exchanging some messages!

```bash
$ cargo run
Received message: Hello, world!
```

## Next Steps

Now that we've setup a working Selium project, it's time to learn about [reusing Selium connections](/seliumlabs/selium/wiki/Getting-Started-Reusing-Connections.md).
