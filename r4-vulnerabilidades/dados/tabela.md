# R4 — vulnerabilidades conhecidas, gerado por analise/regerar.py

## Coleta de 2026-10-20

| Rodada | Go | govulncheck | Base modificada em | Alcançáveis pelo código | das quais da biblioteca padrão | Só em módulos exigidos | Total |
|---|---|---|---|---|---|---|---|
| fork-go1.26.6 | go1.26.6 | v1.7.0 | 2026-10-20T00:20:56Z | **12** | 10 | 9 | 21 |
| original-go1.22.5 | go1.22.5 | v1.7.0 | 2026-10-20T00:20:56Z | **48** | 46 | 38 | 86 |
| original-go1.26.6 | go1.26.6 | v1.7.0 | 2026-10-20T00:20:56Z | **12** | 5 | 19 | 31 |

### O que resta em `fork-go1.26.6`

| Identificador | CVE | Módulo | Alcançável | Correção publicada | Resumo da base |
|---|---|---|---|---|---|
| GO-2026-4883 | CVE-2026-33997 | `github.com/docker/docker` | sim | não | Moby has an Off-by-one error in its plugin privilege validation in github.com/docker/docker |
| GO-2026-4887 | CVE-2026-34040 | `github.com/docker/docker` | sim | não | Moby has AuthZ plugin bypass when provided oversized request bodies in github.com/docker/docker |
| GO-2026-5617 | CVE-2026-42306 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows bind mount redirection |
| GO-2026-5668 | CVE-2026-41568 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows creation of arbitrary files |
| GO-2026-5746 | CVE-2026-41567 | `github.com/docker/docker` | não | não | Docker: 'PUT /containers/{id}/archive' executes container binary on the host in github.com/docker/docker |
| GO-2026-5932 | — | `golang.org/x/crypto` | não | não | The golang.org/x/crypto/openpgp package is unmaintained, unsafe by design, and has known security issues |
| GO-2026-6354 | CVE-2026-78662 | `golang.org/x/crypto` | não | não | Prevent DoS on deadlocked undecided channel in golang.org/x/crypto/ssh |
| GO-2026-6355 | CVE-2026-56855 | `golang.org/x/crypto` | não | não | Prevent DoS on deadlocked established channel in golang.org/x/crypto/ssh |
| GO-2026-6599 | CVE-2026-94448 | `stdlib` | não | não | Reset context tracking on consecutive template expressions in html/template |
| GO-2026-6600 | CVE-2026-97030 | `stdlib` | não | não | Recognize yield as regexp preceder keyword in html/template |
| GO-2026-6603 | CVE-2026-78659 | `stdlib` | sim | v1.26.9 | HTTP/2 server memory exhaustion due to Trailer headers in net/http |
| GO-2026-6604 | CVE-2026-56857 | `stdlib` | não | não | Root.Mkdir(All) can follow junctions out of the root on Windows in os |
| GO-2026-6605 | CVE-2026-56866 | `stdlib` | sim | v1.26.9 | HTTP/1 client connection desynchronization after CONNECT rejection in net/http |
| GO-2026-6607 | CVE-2026-97031 | `stdlib` | sim | v1.26.9 | Reject malformed ECH outer extension references in crypto/tls |
| GO-2026-6608 | CVE-2026-94440 | `stdlib` | sim | v1.26.9 | Memory limit bypass when parsing MIME headers in net/textproto, mime/multipart |
| GO-2026-6609 | CVE-2026-78667 | `stdlib` | sim | v1.26.9 | Lack of limit on size of parsed Range headers in net/http |
| GO-2026-6610 | CVE-2026-78660 | `stdlib` | sim | v1.26.9 | HTTP/2 transport accepts malformed framing-related headers in net/http |
| GO-2026-6611 | CVE-2026-78669 | `stdlib` | sim | v1.26.9 | Excessive CPU consumption from repeated initial window changes in net/http |
| GO-2026-6612 | CVE-2026-78663 | `stdlib` | sim | v1.26.9 | Double flow control refund on HTTP/2 server streams in net/http |
| GO-2026-6613 | CVE-2026-94439 | `stdlib` | sim | v1.26.9 | HTTP/1 server connection desynchronization after 2xx CONNECT response in net/http |
| GO-2026-6617 | CVE-2026-97032 | `stdlib` | sim | v1.26.9 | HTTP/2 server crash due to HPACK encoder race in net/http |

## Coleta de 2026-11-03

| Rodada | Go | govulncheck | Base modificada em | Alcançáveis pelo código | das quais da biblioteca padrão | Só em módulos exigidos | Total |
|---|---|---|---|---|---|---|---|
| fork-81d6c21-go1.26.10 | go1.26.10 | v1.7.0 | 2026-11-02T22:01:43Z | **2** | 0 | 4 | 6 |
| fork-e68c68d-go1.26.6 | go1.26.6 | v1.7.0 | 2026-11-02T22:01:43Z | **13** | 11 | 11 | 24 |

### O que resta em `fork-81d6c21-go1.26.10`

| Identificador | CVE | Módulo | Alcançável | Correção publicada | Resumo da base |
|---|---|---|---|---|---|
| GO-2026-4883 | CVE-2026-33997 | `github.com/docker/docker` | sim | não | Moby has an Off-by-one error in its plugin privilege validation in github.com/docker/docker |
| GO-2026-4887 | CVE-2026-34040 | `github.com/docker/docker` | sim | não | Moby has AuthZ plugin bypass when provided oversized request bodies in github.com/docker/docker |
| GO-2026-5617 | CVE-2026-42306 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows bind mount redirection |
| GO-2026-5668 | CVE-2026-41568 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows creation of arbitrary files |
| GO-2026-5746 | CVE-2026-41567 | `github.com/docker/docker` | não | não | Docker: 'PUT /containers/{id}/archive' executes container binary on the host in github.com/docker/docker |
| GO-2026-5932 | — | `golang.org/x/crypto` | não | não | The golang.org/x/crypto/openpgp package is unmaintained, unsafe by design, and has known security issues |

### O que resta em `fork-e68c68d-go1.26.6`

| Identificador | CVE | Módulo | Alcançável | Correção publicada | Resumo da base |
|---|---|---|---|---|---|
| GO-2026-4883 | CVE-2026-33997 | `github.com/docker/docker` | sim | não | Moby has an Off-by-one error in its plugin privilege validation in github.com/docker/docker |
| GO-2026-4887 | CVE-2026-34040 | `github.com/docker/docker` | sim | não | Moby has AuthZ plugin bypass when provided oversized request bodies in github.com/docker/docker |
| GO-2026-5617 | CVE-2026-42306 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows bind mount redirection |
| GO-2026-5668 | CVE-2026-41568 | `github.com/docker/docker` | não | não | Race condition in 'docker cp' in github.com/docker/docker allows creation of arbitrary files |
| GO-2026-5746 | CVE-2026-41567 | `github.com/docker/docker` | não | não | Docker: 'PUT /containers/{id}/archive' executes container binary on the host in github.com/docker/docker |
| GO-2026-5932 | — | `golang.org/x/crypto` | não | não | The golang.org/x/crypto/openpgp package is unmaintained, unsafe by design, and has known security issues |
| GO-2026-6354 | CVE-2026-78662 | `golang.org/x/crypto` | não | não | Prevent DoS on deadlocked undecided channel in golang.org/x/crypto/ssh |
| GO-2026-6355 | CVE-2026-56855 | `golang.org/x/crypto` | não | não | Prevent DoS on deadlocked established channel in golang.org/x/crypto/ssh |
| GO-2026-6599 | CVE-2026-94448 | `stdlib` | não | não | Reset context tracking on consecutive template expressions in html/template |
| GO-2026-6600 | CVE-2026-97030 | `stdlib` | não | não | Recognize yield as regexp preceder keyword in html/template |
| GO-2026-6603 | CVE-2026-78659 | `stdlib` | sim | v1.26.9 | HTTP/2 server memory exhaustion due to Trailer headers in net/http |
| GO-2026-6604 | CVE-2026-56857 | `stdlib` | não | não | Root.Mkdir(All) can follow junctions out of the root on Windows in os |
| GO-2026-6605 | CVE-2026-56866 | `stdlib` | sim | v1.26.9 | HTTP/1 client connection desynchronization after CONNECT rejection in net/http |
| GO-2026-6607 | CVE-2026-97031 | `stdlib` | sim | v1.26.9 | Reject malformed ECH outer extension references in crypto/tls |
| GO-2026-6608 | CVE-2026-94440 | `stdlib` | sim | v1.26.9 | Memory limit bypass when parsing MIME headers in net/textproto, mime/multipart |
| GO-2026-6609 | CVE-2026-78667 | `stdlib` | sim | v1.26.9 | Lack of limit on size of parsed Range headers in net/http |
| GO-2026-6610 | CVE-2026-78660 | `stdlib` | sim | v1.26.9 | HTTP/2 transport accepts malformed framing-related headers in net/http |
| GO-2026-6611 | CVE-2026-78669 | `stdlib` | sim | v1.26.9 | Excessive CPU consumption from repeated initial window changes in net/http |
| GO-2026-6612 | CVE-2026-78663 | `stdlib` | sim | v1.26.9 | Double flow control refund on HTTP/2 server streams in net/http |
| GO-2026-6613 | CVE-2026-94439 | `stdlib` | sim | v1.26.9 | HTTP/1 server connection desynchronization after 2xx CONNECT response in net/http |
| GO-2026-6617 | CVE-2026-97032 | `stdlib` | sim | v1.26.9 | HTTP/2 server crash due to HPACK encoder race in net/http |
| GO-2026-6809 | CVE-2026-111943 | `stdlib` | sim | v1.26.10 | Distrust compromised intermediate certificates in crypto/x509 |
| GO-2026-6860 | CVE-2026-78661 | `golang.org/x/net` | não | não | Avoid quadratic complexity when coalescing text nodes in html in golang.org/x/net |
| GO-2026-6866 | CVE-2026-97045 | `golang.org/x/net` | não | não | Check all ancestor namespace transitions when rendering raw text in html in golang.org/x/net |
