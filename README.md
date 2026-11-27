![java-bitcore-client Java client library](assets/bitcore-wallet-banner-desktop-wallet-grey.webp)

# java-bitcore-client Java client library

Maven library that talks to Bitcore services from the JVM, with one client class per resource.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


The downloads above are the companion Bitcore Wallet desktop application. This repository is the Java library that server applications use to reach the API.

## What this repository does

The library wraps the service API in typed Java objects. Each resource has its own client class: invoices, bills, refunds, payouts, payout recipients, payout groups, settlements, ledgers, wallets, rates, currencies and authorization. A caller builds a configuration once, creates a client, and calls a method that returns a parsed object instead of a JSON string.

Configuration covers the environment, the private key used to sign requests and the token that identifies the caller. The Config class reads those values from a file, ConfigFilePath points at a specific location, Environment selects the endpoint set, and PrivateKey handles the signing material. HttpRequestFactory builds and signs the requests so the client classes stay thin, and the error types describe what the service rejected.

Because the API is signed rather than keyed with a bearer token alone, the library owns the request signing path. That is the part callers should not reimplement, and it is the reason the client exists as a library instead of a set of copyable snippets.

## Who uses it

Java and Kotlin services that accept payments, run payouts or reconcile settlements use the library as their only dependency on the API. It fits the JVM stack that most back offices already run: Maven for the build, Jackson for the JSON mapping and SLF4J for logging, all declared as regular dependencies.

The repository also serves as a working reference for teams that write their own client in another language, because each resource client shows the fields, the required parameters and the shape of the response.

## Setup

Add the dependency to a Maven project and build a client from a configuration file:

```xml
<dependency>
  <groupId>com.bitpay</groupId>
  <artifactId>bitpay_sdk</artifactId>
  <version>9.0.2</version>
</dependency>
```

```java
Config config = new Config();
config.setEnvironment(Environment.TEST);
Client client = new Client(config, "merchant-token");

Invoice invoice = Invoice.create(client, new InvoiceParams(100.0, "USD"));
System.out.println(invoice.getId());
```

The build targets Java 8 and packages a jar. Checkstyle rules in config/checkstyle enforce the code style during the build, and the two workflows in .github keep the jar and the Javadoc current. The Javadoc site is committed under docs/ so it can be read without building the project.

## Contents

- src/ holds the sources, including the client classes, the configuration, the request factory and the model objects.
- config/checkstyle carries the style rules and the suppressions used by the build.
- docs/ contains the generated Javadoc, with an entry page for each client class and for the setup helpers.
- pom.xml declares the Maven coordinates, the Java 8 target, the SLF4J and Jackson versions and the MIT license.
- LICENSE.md keeps the upstream license text.
- .github/workflows builds the project and publishes the documentation.

## How the pieces fit

A request starts with a Config, which knows the environment and the signing key. The Client combines that with the caller's token, and the resource client turns a method call into a request through HttpRequestFactory, which signs the payload before it leaves the JVM. The response is mapped with Jackson into the model class that the method returns.

Separating the clients by resource keeps the surface small: an invoice service depends on InvoiceClient and RefundClient, a payout service on PayoutClient and PayoutRecipientsClient, and neither has to know about the other's fields.

## A typical invoice flow

An order service creates an invoice with an amount, a currency and a reference to its own order id, then stores the invoice id that comes back. A scheduled job reads the invoice status through the same client and marks the order paid when the status says so, which keeps the service independent of any callback that might be missed. A refund is created against the original invoice id, and a payout is created from a recipient list that was registered first.

Each of those steps is one client class and one method. The invoice service depends on InvoiceClient and RefundClient, the payout service on PayoutRecipientsClient, PayoutClient and PayoutGroupClient, and the reconciliation job on SettlementClient and LedgerClient. Splitting the clients by resource means a service only compiles against the classes it actually calls, and the signing path stays in one place for all of them.

## Documentation and license

The Javadoc under docs/ is the reference for every method, and the setup page describes the configuration file and the environment values. The two workflows keep that documentation and the jar in step with the sources, so the published Javadoc matches the version declared in pom.xml. The project is published under the MIT license declared in pom.xml, and LICENSE.md keeps the upstream notice as published. Issues about the library belong in this repository, and questions about the desktop wallet belong in the [Bitcore Wallet repository](https://github.com/bitcore-projects/Bitcore-Wallet).
