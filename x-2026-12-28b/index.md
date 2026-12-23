---
title: "What happens when you type a URL: the 60-second answer + 10 follow-ups"
---

# What happens when you type a URL: the 60-second answer + 10 follow-ups

## Say this in 60 seconds
> The browser reads the URL and checks its cache. If it needs the server, it finds the IP address with DNS, using cached answers when it can. It opens a TCP connection, then TLS checks the certificate and sets up encryption. With HTTP/3 it uses QUIC instead of TCP.
>
> Then it sends a GET request. A CDN may answer it. If not, it goes through a load balancer to the app and maybe a database. The HTML comes back. The browser builds the DOM and CSSOM, makes the render tree, does layout and paints the page.

Then stop, and let them pick where to go deeper.

## 10 follow-ups
1. **You typed only example.com. How does it pick HTTPS?** Browsers often try HTTPS first. If the site is on the HSTS list, plain HTTP is never used.
2. **Who actually finds the IP?** Your resolver. It asks a root server, then the .com servers, then the site's own DNS. The root doesn't give the final IP.
3. **What's a TTL?** How long a DNS answer can be cached.
4. **Why three messages in TCP?** Both sides need to agree on starting sequence numbers and know the other one heard them.
5. **TLS or TCP first?** TCP, then TLS. QUIC does both together.
6. **What does the certificate prove?** That the server controls that domain. It doesn't prove the business is honest.
7. **What's the difference between 301 and 302?** 301 is permanent, 302 is temporary.
8. **What does 304 mean?** Your cached copy is still good.
9. **What blocks rendering?** CSS, and normal scripts in the head. `defer` lets HTML parsing go on.
10. **It's slow. Where do you look?** The Network tab. Slow first byte points to the server. A long download points to size. If both are fast, look at rendering.

## Mistakes that cost marks
- Skipping every cache
- Saying the root server returns the IP
- Putting TLS before TCP
- Saying HTTP/3 runs on TCP

## Try it now
Open DevTools → Network, reload any site and click the first request → Timing. You'll see DNS, connection, TLS and waiting time.

## Sources (checked 23 Dec 2026)
- [MDN: How browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work)
- [Chrome: what happens in navigation](https://developer.chrome.com/blog/inside-browser-part2)
- [web.dev: HTTP cache](https://web.dev/articles/http-cache) and [render tree](https://web.dev/articles/critical-rendering-path/render-tree-construction)
- [AWS: what is DNS](https://aws.amazon.com/route53/what-is-dns/)
- [RFC 9293 TCP](https://www.rfc-editor.org/rfc/rfc9293), [RFC 9114 HTTP/3](https://www.rfc-editor.org/rfc/rfc9114), [RFC 6797 HSTS](https://www.rfc-editor.org/rfc/rfc6797)

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
