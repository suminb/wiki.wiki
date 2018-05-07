# Security

## DNS Over HTTPS

### Rationale

http://www.zdnet.co.kr/news/news_view.asp?artice_id=20180504183255

### Mac OS X

> Here's how to use it with DNS-over-HTTPS on OS X / MacOS:
>
>     brew install dnscrypt-proxy
>
> Change line 25 in `/usr/local/etc/dnscrypt-proxy.toml` to `server_names = ['cloudflare']`
>
>     sudo brew services restart dnscrypt-proxy
>
> Then change your DNS server to `127.0.0.1`.

https://news.ycombinator.com/item?id=16729705

### Firefox

https://www.ghacks.net/2018/04/02/configure-dns-over-https-in-firefox/

### Windows

https://simplednscrypt.org

### iOS

https://itunes.apple.com/us/app/dnscloak-dnscrypt-doh-client/id1330471557?mt=8

### Android

https://play.google.com/store/apps/details?id=app.intra

### Other

https://github.com/jedisct1/dnscrypt-proxy

### Test

https://dnsleaktest.com