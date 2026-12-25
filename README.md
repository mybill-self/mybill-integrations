# MyBill App Store — package index

Signed index of every integration available in the [MyBill](https://mybill.com.bd) App Store: payment gateways, server modules, domain registrars and infrastructure providers.

Install any of these from **Admin → App Store** inside MyBill. The App Store verifies each package's signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails. You do not need to download anything from here by hand.

## The index

- [`catalog.json`](https://github.com/mybill-self/mybill-integrations/releases/download/catalog/catalog.json) — every published package, its version, checksum and download URL
- [`catalog.json.sig`](https://github.com/mybill-self/mybill-integrations/releases/download/catalog/catalog.json.sig) — detached ECDSA P-256 signature over `catalog.json`

## Available integrations

### Payment Gateways (44)

| Integration | Version | Repository |
| --- | --- | --- |
| 2Checkout (Verifone) | 1.0.1 | [mybill-twocheckout](https://github.com/mybill-self/mybill-twocheckout) |
| aamarPay | 1.0.1 | [mybill-aamarpay](https://github.com/mybill-self/mybill-aamarpay) |
| Authorize.Net | 1.0.1 | [mybill-authorizenet](https://github.com/mybill-self/mybill-authorizenet) |
| Binance Pay | 1.0.0 | [mybill-binancepay](https://github.com/mybill-self/mybill-binancepay) |
| bKash | 1.0.1 | [mybill-bkash](https://github.com/mybill-self/mybill-bkash) |
| BTCPay Server | 1.0.1 | [mybill-btcpay](https://github.com/mybill-self/mybill-btcpay) |
| Cashmaal | 1.0.1 | [mybill-cashmaal](https://github.com/mybill-self/mybill-cashmaal) |
| Checkout.com | 1.0.1 | [mybill-checkoutcom](https://github.com/mybill-self/mybill-checkoutcom) |
| Coinbase Commerce | 1.0.0 | [mybill-coinbasecommerce](https://github.com/mybill-self/mybill-coinbasecommerce) |
| CoinGate | 1.0.0 | [mybill-coingate](https://github.com/mybill-self/mybill-coingate) |
| CoinPayments | 1.0.1 | [mybill-coinpayments](https://github.com/mybill-self/mybill-coinpayments) |
| EPS | 1.0.1 | [mybill-eps](https://github.com/mybill-self/mybill-eps) |
| Flutterwave | 1.0.0 | [mybill-flutterwave](https://github.com/mybill-self/mybill-flutterwave) |
| GoCardless | 1.0.0 | [mybill-gocardless](https://github.com/mybill-self/mybill-gocardless) |
| Instamojo | 1.0.0 | [mybill-instamojo](https://github.com/mybill-self/mybill-instamojo) |
| iyzico | 1.0.0 | [mybill-iyzico](https://github.com/mybill-self/mybill-iyzico) |
| Mercado Pago | 1.0.0 | [mybill-mercadopago](https://github.com/mybill-self/mybill-mercadopago) |
| Mollie | 1.0.0 | [mybill-mollie](https://github.com/mybill-self/mybill-mollie) |
| N-Genius (Network International) | 1.0.0 | [mybill-ngenius](https://github.com/mybill-self/mybill-ngenius) |
| Nagad | 1.0.1 | [mybill-nagad](https://github.com/mybill-self/mybill-nagad) |
| NoCustPay | 1.0.0 | [mybill-nocustpay](https://github.com/mybill-self/mybill-nocustpay) |
| NOWPayments | 1.0.0 | [mybill-nowpayments](https://github.com/mybill-self/mybill-nowpayments) |
| OxaPay | 1.0.1 | [mybill-oxapay](https://github.com/mybill-self/mybill-oxapay) |
| Paddle | 1.0.0 | [mybill-paddle](https://github.com/mybill-self/mybill-paddle) |
| Pathao Pay | 1.0.0 | [mybill-pathaopay](https://github.com/mybill-self/mybill-pathaopay) |
| Payeer | 1.0.0 | [mybill-payeer](https://github.com/mybill-self/mybill-payeer) |
| PayHere | 1.0.0 | [mybill-payhere](https://github.com/mybill-self/mybill-payhere) |
| Payku | 1.0.1 | [mybill-payku](https://github.com/mybill-self/mybill-payku) |
| Paymob | 1.0.1 | [mybill-paymob](https://github.com/mybill-self/mybill-paymob) |
| PayPal | 1.0.1 | [mybill-paypal](https://github.com/mybill-self/mybill-paypal) |
| Paystack | 1.0.0 | [mybill-paystack](https://github.com/mybill-self/mybill-paystack) |
| PayStation | 1.0.1 | [mybill-paystation](https://github.com/mybill-self/mybill-paystation) |
| Paytm | 1.0.0 | [mybill-paytm](https://github.com/mybill-self/mybill-paytm) |
| Perfect Money | 1.0.0 | [mybill-perfectmoney](https://github.com/mybill-self/mybill-perfectmoney) |
| PipraPay | 1.0.0 | [mybill-piprapay](https://github.com/mybill-self/mybill-piprapay) |
| Profess0rPay | 1.0.0 | [mybill-profess0rpay](https://github.com/mybill-self/mybill-profess0rpay) |
| Razorpay | 1.0.0 | [mybill-razorpay](https://github.com/mybill-self/mybill-razorpay) |
| shurjoPay | 1.0.1 | [mybill-shurjopay](https://github.com/mybill-self/mybill-shurjopay) |
| Skrill | 1.0.1 | [mybill-skrill](https://github.com/mybill-self/mybill-skrill) |
| SSLCOMMERZ | 1.0.1 | [mybill-sslcommerz](https://github.com/mybill-self/mybill-sslcommerz) |
| Stripe | 1.0.1 | [mybill-stripe](https://github.com/mybill-self/mybill-stripe) |
| Tap Payments | 1.0.0 | [mybill-tappayments](https://github.com/mybill-self/mybill-tappayments) |
| toyyibPay | 1.0.0 | [mybill-toyyibpay](https://github.com/mybill-self/mybill-toyyibpay) |
| UddoktaPay | 1.0.0 | [mybill-uddoktapay](https://github.com/mybill-self/mybill-uddoktapay) |

### Server Modules (27)

| Integration | Version | Repository |
| --- | --- | --- |
| aaPanel | 1.0.0 | [mybill-aapanel](https://github.com/mybill-self/mybill-aapanel) |
| adminbolt | 1.0.0 | [mybill-adminbolt](https://github.com/mybill-self/mybill-adminbolt) |
| CentOS Web Panel (CWP / CWPpro) | 1.0.0 | [mybill-cwp](https://github.com/mybill-self/mybill-cwp) |
| CloudPanel | 1.0.1 | [mybill-cloudpanel](https://github.com/mybill-self/mybill-cloudpanel) |
| cPanel / WHM | 1.0.1 | [mybill-cpanel](https://github.com/mybill-self/mybill-cpanel) |
| cPanel Licensing | 1.0.0 | [mybill-cpanel-licensing](https://github.com/mybill-self/mybill-cpanel-licensing) |
| CyberPanel | 1.0.0 | [mybill-cyberpanel](https://github.com/mybill-self/mybill-cyberpanel) |
| DirectAdmin | 1.0.0 | [mybill-directadmin](https://github.com/mybill-self/mybill-directadmin) |
| Enhance | 1.0.0 | [mybill-enhance](https://github.com/mybill-self/mybill-enhance) |
| FlyPanel | 1.0.0 | [mybill-flypanel](https://github.com/mybill-self/mybill-flypanel) |
| GoGetSSL | 1.0.0 | [mybill-gogetssl](https://github.com/mybill-self/mybill-gogetssl) |
| Infrastructure Provider (OVHcloud, Hetzner, Contabo…) | 1.0.0 | [mybill-provider](https://github.com/mybill-self/mybill-provider) |
| InterWorx | 1.0.0 | [mybill-interworx](https://github.com/mybill-self/mybill-interworx) |
| LiteSpeed Licenses | 1.0.0 | [mybill-litespeed](https://github.com/mybill-self/mybill-litespeed) |
| MXroute | 1.0.0 | [mybill-mxroute](https://github.com/mybill-self/mybill-mxroute) |
| MyBill License | 1.0.0 | [mybill-mybill-license](https://github.com/mybill-self/mybill-mybill-license) |
| NameCrane CraneMail | 1.0.0 | [mybill-namecrane-mail](https://github.com/mybill-self/mybill-namecrane-mail) |
| NexPanel | 1.0.0 | [mybill-nexpanel](https://github.com/mybill-self/mybill-nexpanel) |
| Plesk | 1.0.0 | [mybill-plesk](https://github.com/mybill-self/mybill-plesk) |
| Positive Mailbox | 1.0.0 | [mybill-positivemailbox](https://github.com/mybill-self/mybill-positivemailbox) |
| Proxmox VE | 1.0.0 | [mybill-proxmox](https://github.com/mybill-self/mybill-proxmox) |
| Site.pro Website Builder | 1.0.0 | [mybill-sitepro](https://github.com/mybill-self/mybill-sitepro) |
| SolusVM | 1.0.0 | [mybill-solusvm](https://github.com/mybill-self/mybill-solusvm) |
| VirtFusion | 1.0.0 | [mybill-virtfusion](https://github.com/mybill-self/mybill-virtfusion) |
| Virtualizor | 1.0.0 | [mybill-virtualizor](https://github.com/mybill-self/mybill-virtualizor) |
| Webuzo | 1.0.0 | [mybill-webuzo](https://github.com/mybill-self/mybill-webuzo) |
| WP Squared | 1.0.0 | [mybill-wpsquared](https://github.com/mybill-self/mybill-wpsquared) |

### Domain Registrars (20)

| Integration | Version | Repository |
| --- | --- | --- |
| Atak Domain | 1.0.0 | [mybill-atakdomain](https://github.com/mybill-self/mybill-atakdomain) |
| ConnectReseller | 1.0.0 | [mybill-connectreseller](https://github.com/mybill-self/mybill-connectreseller) |
| Cosmotown | 1.0.0 | [mybill-cosmotown](https://github.com/mybill-self/mybill-cosmotown) |
| DomainNameAPI | 1.0.0 | [mybill-domainnameapi](https://github.com/mybill-self/mybill-domainnameapi) |
| Dynadot | 1.0.0 | [mybill-dynadot](https://github.com/mybill-self/mybill-dynadot) |
| get.bd | 1.0.0 | [mybill-getbd](https://github.com/mybill-self/mybill-getbd) |
| Liquid (ResellerCamp) | 1.0.0 | [mybill-liquid](https://github.com/mybill-self/mybill-liquid) |
| Namecheap | 1.0.0 | [mybill-namecheap](https://github.com/mybill-self/mybill-namecheap) |
| NameCrane | 1.0.0 | [mybill-namecrane](https://github.com/mybill-self/mybill-namecrane) |
| Namely (BD) | 1.0.1 | [mybill-namely](https://github.com/mybill-self/mybill-namely) |
| NameSilo | 1.0.0 | [mybill-namesilo](https://github.com/mybill-self/mybill-namesilo) |
| Openprovider | 1.0.0 | [mybill-openprovider](https://github.com/mybill-self/mybill-openprovider) |
| OVHcloud | 1.0.0 | [mybill-ovh](https://github.com/mybill-self/mybill-ovh) |
| Realtime Register | 1.0.0 | [mybill-realtimeregister](https://github.com/mybill-self/mybill-realtimeregister) |
| Resellbiz | 1.0.0 | [mybill-resellbiz](https://github.com/mybill-self/mybill-resellbiz) |
| Resellcube | 1.0.0 | [mybill-resellcube](https://github.com/mybill-self/mybill-resellcube) |
| ResellerClub | 1.0.0 | [mybill-resellerclub](https://github.com/mybill-self/mybill-resellerclub) |
| Sav | 1.0.0 | [mybill-sav](https://github.com/mybill-self/mybill-sav) |
| Spaceship | 1.0.0 | [mybill-spaceship](https://github.com/mybill-self/mybill-spaceship) |
| WBeen | 1.0.0 | [mybill-wbeen](https://github.com/mybill-self/mybill-wbeen) |

### Infrastructure Providers (14)

| Integration | Version | Repository |
| --- | --- | --- |
| BDIX VPS | 1.0.0 | [mybill-bdixvps](https://github.com/mybill-self/mybill-bdixvps) |
| Contabo | 1.0.1 | [mybill-contabo](https://github.com/mybill-self/mybill-contabo) |
| DataWagon | 1.0.0 | [mybill-datawagon](https://github.com/mybill-self/mybill-datawagon) |
| DigitalOcean | 1.0.0 | [mybill-digitalocean](https://github.com/mybill-self/mybill-digitalocean) |
| Hetzner | 1.0.0 | [mybill-hetzner](https://github.com/mybill-self/mybill-hetzner) |
| Hostinger | 1.0.0 | [mybill-hostinger](https://github.com/mybill-self/mybill-hostinger) |
| HostingOxygen Cloud | 1.0.1 | [mybill-hostingoxygen](https://github.com/mybill-self/mybill-hostingoxygen) |
| InterServer | 1.0.0 | [mybill-interserver](https://github.com/mybill-self/mybill-interserver) |
| Leaseweb | 1.0.0 | [mybill-leaseweb](https://github.com/mybill-self/mybill-leaseweb) |
| Mailcheap | 1.0.1 | [mybill-mailcheap](https://github.com/mybill-self/mybill-mailcheap) |
| MetroVPS B2B | 1.0.0 | [mybill-metrovps](https://github.com/mybill-self/mybill-metrovps) |
| OVHcloud Canada | 1.0.0 | [mybill-ovh-ca](https://github.com/mybill-self/mybill-ovh-ca) |
| OVHcloud Europe | 1.0.0 | [mybill-ovh-eu](https://github.com/mybill-self/mybill-ovh-eu) |
| Vultr | 1.0.0 | [mybill-vultr](https://github.com/mybill-self/mybill-vultr) |

## Licence

Proprietary. Packages are distributed in encoded form and require a valid MyBill licence to run. All rights reserved.
