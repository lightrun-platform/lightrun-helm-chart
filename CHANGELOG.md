
<a name="v3.58.7"></a>
## [v3.58.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.6...v3.58.7) - 2026-12-31



### Versions

| Service                      | Repository                               | Tag                              |
|------------------------------|------------------------------------------|----------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.4-release.caec709669        |
| backend                      | lightruncom/server                       | 1.99.4-release.caec709669        |
| crons                        | lightruncom/server                       | 1.99.4-release.caec709669        |
| data_streamer                | lightruncom/data-streamer                | 4.125.0-alpine-3.25.1-r13.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.4-release.caec709669        |
| keycloak                     | lightruncom/keycloak                     | 1.99.4-release.caec709669        |
| mysql                        | mysql                                    | 8.4.10                           |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.4-release.caec709669        |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.2-alpine.lr-14               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.1-r13.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.1-r13.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.4-release.caec709669        |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.4-release.caec709669        |


 
 


### Added (1 change)

- [router-trusted-proxies (#424)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d11114a)


  The router accepts X-Forwarded-For only from general.router.trusted_proxies, and sends the verified client address upstream when the list is restricted. The default is unchanged.


### Security (4 changes)

- [bump chart-helper->0.3.0-alpine-3.25.1-r13.lr-0, data-streamer->4.125.0-alpine-3.25.1-r13.lr-0, rabbitmq->4.4.2-alpine.lr-14, redis->7.4.12-alpine-3.25.1-r13.lr-0, router->1.30.9-r0-alpine-3.25.1-r13.lr-0 (#426)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8574eea)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r12.lr-0, data-streamer->4.125.0-alpine-3.25.1-r12.lr-0, rabbitmq->4.4.2-alpine.lr-13, redis->7.4.12-alpine-3.25.1-r12.lr-0, router->1.30.9-r0-alpine-3.25.1-r12.lr-0 (#425)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/69ada35)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r11.lr-0, data-streamer->4.125.0-alpine-3.25.1-r11.lr-0, rabbitmq->4.4.2-alpine.lr-12, redis->7.4.12-alpine-3.25.1-r11.lr-0, router->1.30.9-r0-alpine-3.25.1-r11.lr-0 (#423)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6770da5)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r10.lr-0, data-streamer->4.125.0-alpine-3.25.1-r10.lr-0, rabbitmq->4.4.2-alpine.lr-11, redis->7.4.12-alpine-3.25.1-r10.lr-0, router->1.30.9-r0-alpine-3.25.1-r10.lr-0 (#421)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6158196)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.58.6"></a>
## [v3.58.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.5...v3.58.6) - 2026-12-27



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.4-release.caec709669       |
| backend                      | lightruncom/server                       | 1.99.4-release.caec709669       |
| crons                        | lightruncom/server                       | 1.99.4-release.caec709669       |
| data_streamer                | lightruncom/data-streamer                | 4.125.0-alpine-3.25.1-r9.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.4-release.caec709669       |
| keycloak                     | lightruncom/keycloak                     | 1.99.4-release.caec709669       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.4-release.caec709669       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.2-alpine.lr-10              |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.1-r9.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.1-r9.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.4-release.caec709669       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.4-release.caec709669       |














 
 


### Security (17 changes)

- [bump chart-helper->0.3.0-alpine-3.25.1-r9.lr-0, data-streamer->4.125.0, rabbitmq->4.4.2-alpine.lr-10, redis->7.4.12-alpine-3.25.1-r9.lr-0, router->1.30.9-r0-alpine-3.25.1-r9.lr-0 (#420)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5cf551d)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r8.lr-0, data-streamer->4.124.0-alpine-3.25.1-r8.lr-0, rabbitmq->4.4.2-alpine.lr-9, redis->7.4.12-alpine-3.25.1-r8.lr-0, router->1.30.9-r0-alpine-3.25.1-r8.lr-0 (#417)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7bb3cdf)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r7.lr-0, data-streamer->4.124.0-alpine-3.25.1-r7.lr-0, rabbitmq->4.4.2-alpine.lr-8, redis->7.4.12-alpine-3.25.1-r7.lr-0, router->1.30.9-r0-alpine-3.25.1-r7.lr-0 (#416)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/80d0524)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r6.lr-0, data-streamer->4.124.0-alpine-3.25.1-r6.lr-0, rabbitmq->4.4.2-alpine.lr-7, redis->7.4.12-alpine-3.25.1-r6.lr-0, router->1.30.9-r0-alpine-3.25.1-r6.lr-0 (#413)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7078750)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r5.lr-0, data-streamer->4.124.0-alpine-3.25.1-r5.lr-0, rabbitmq->4.4.2-alpine.lr-6, redis->7.4.12-alpine-3.25.1-r5.lr-0, router->1.30.9-r0-alpine-3.25.1-r5.lr-0 (#411)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0859c65)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r4.lr-0, data-streamer->4.124.0-alpine-3.25.1-r4.lr-0, rabbitmq->4.4.2-alpine.lr-5, redis->7.4.12-alpine-3.25.1-r4.lr-0, router->1.30.9-r0-alpine-3.25.1-r4.lr-0 (#410)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1ca4906)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r3.lr-0, data-streamer->4.124.0-alpine-3.25.1-r3.lr-0, rabbitmq->4.4.2-alpine.lr-4, redis->7.4.12-alpine-3.25.1-r3.lr-0, router->1.30.9-r0-alpine-3.25.1-r3.lr-0 (#408)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/072978e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r2.lr-0, data-streamer->4.124.0, rabbitmq->4.4.2-alpine.lr-3, redis->7.4.12-alpine-3.25.1-r2.lr-0, router->1.30.9-r0-alpine-3.25.1-r2.lr-0 (#405)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3caf227)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r1.lr-0, data-streamer->4.123.0-alpine-3.25.1-r1.lr-0, rabbitmq->4.4.2-alpine.lr-2, redis->7.4.12-alpine-3.25.1-r1.lr-0, router->1.30.9-r0-alpine-3.25.1-r1.lr-0 (#403)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1bcebe4)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r0.lr-0, data-streamer->4.123.0-alpine-3.25.1-r0.lr-0, rabbitmq->4.4.2-alpine.lr-1, redis->7.4.12-alpine-3.25.1-r0.lr-0, router->1.30.9-r0-alpine-3.25.1-r0.lr-0 (#401)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b93a37d)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r4.lr-0, data-streamer->4.123.0-alpine-3.25.0-r4.lr-0, rabbitmq->4.4.2-alpine, redis->7.4.12-alpine-3.25.0-r4.lr-0, router->1.30.9-r0-alpine-3.25.0-r4.lr-0 (#399)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b9be875)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r3.lr-0, data-streamer->4.123.0-alpine-3.25.0-r3.lr-0, rabbitmq->4.4.1-alpine.lr-9, redis->7.4.12-alpine-3.25.0-r3.lr-0, router->1.30.9-r0-alpine-3.25.0-r3.lr-0 (#396)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/44647f3)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r2.lr-0, data-streamer->4.123.0, rabbitmq->4.4.1-alpine.lr-8, redis->7.4.12-alpine-3.25.0-r2.lr-0, router->1.30.9-r0 (#395)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1842d5f)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r1.lr-0, data-streamer->4.122.0, rabbitmq->4.4.1-alpine.lr-7, redis->7.4.12-alpine-3.25.0-r1.lr-0, router->1.30.8-r4-alpine-3.25.0-r1.lr-0 (#392)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/05af1ca)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r0.lr-0, data-streamer->4.121.0, rabbitmq->4.4.1-alpine.lr-6, redis->7.4.12-alpine-3.25.0-r0.lr-0, router->1.30.8-r4 (#388)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f6c8019)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r8.lr-0, data-streamer->4.120.0-alpine-3.24.4-r8.lr-0, rabbitmq->4.4.1-alpine.lr-5, redis->7.4.12-alpine-3.24.4-r8.lr-0, router->1.30.8-r1 (#384)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d114d24)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r7.lr-0, data-streamer->4.120.0, rabbitmq->4.4.1-alpine.lr-4, redis->7.4.12-alpine-3.24.4-r7.lr-0, router->1.30.8-r0-alpine-3.24.4-r7.lr-0 (#382)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1768d80)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Added (1 change)

- [mixpanel-sanitization-identity-salt-secret (#393)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e24ef0a)
 
 
 


### Documentation (1 change)

- [lightrun-diagnostics (#390)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b892fe4)


  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.58.5"></a>
## [v3.58.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.4...v3.58.5) - 2026-12-27



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.4-release.caec709669       |
| backend                      | lightruncom/server                       | 1.99.4-release.caec709669       |
| crons                        | lightruncom/server                       | 1.99.4-release.caec709669       |
| data_streamer                | lightruncom/data-streamer                | 4.125.0-alpine-3.25.1-r9.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.4-release.caec709669       |
| keycloak                     | lightruncom/keycloak                     | 1.99.4-release.caec709669       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.4-release.caec709669       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.2-alpine.lr-10              |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.1-r9.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.1-r9.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.4-release.caec709669       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.4-release.caec709669       |
 
 


### Security (5 changes)

- [bump chart-helper->0.3.0-alpine-3.25.1-r9.lr-0, data-streamer->4.125.0, rabbitmq->4.4.2-alpine.lr-10, redis->7.4.12-alpine-3.25.1-r9.lr-0, router->1.30.9-r0-alpine-3.25.1-r9.lr-0 (#419)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/006e2e7)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r8.lr-0, data-streamer->4.124.0-alpine-3.25.1-r8.lr-0, rabbitmq->4.4.2-alpine.lr-9, redis->7.4.12-alpine-3.25.1-r8.lr-0, router->1.30.9-r0-alpine-3.25.1-r8.lr-0 (#418)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/140c8e6)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r7.lr-0, data-streamer->4.124.0-alpine-3.25.1-r7.lr-0, rabbitmq->4.4.2-alpine.lr-8, redis->7.4.12-alpine-3.25.1-r7.lr-0, router->1.30.9-r0-alpine-3.25.1-r7.lr-0 (#415)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f0f3fee)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r6.lr-0, data-streamer->4.124.0-alpine-3.25.1-r6.lr-0, rabbitmq->4.4.2-alpine.lr-7, redis->7.4.12-alpine-3.25.1-r6.lr-0, router->1.30.9-r0-alpine-3.25.1-r6.lr-0 (#414)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/deca8f4)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r5.lr-0, data-streamer->4.124.0-alpine-3.25.1-r5.lr-0, rabbitmq->4.4.2-alpine.lr-6, redis->7.4.12-alpine-3.25.1-r5.lr-0, router->1.30.9-r0-alpine-3.25.1-r5.lr-0 (#412)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8b24ccb)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.58.4"></a>
## [v3.58.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.3...v3.58.4) - 2026-12-21



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.4-release.caec709669       |
| backend                      | lightruncom/server                       | 1.99.4-release.caec709669       |
| crons                        | lightruncom/server                       | 1.99.4-release.caec709669       |
| data_streamer                | lightruncom/data-streamer                | 4.124.0-alpine-3.25.1-r4.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.4-release.caec709669       |
| keycloak                     | lightruncom/keycloak                     | 1.99.4-release.caec709669       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.4-release.caec709669       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.2-alpine.lr-5               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.1-r4.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.1-r4.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.4-release.caec709669       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.4-release.caec709669       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.25.1-r4.lr-0, data-streamer->4.124.0-alpine-3.25.1-r4.lr-0, rabbitmq->4.4.2-alpine.lr-5, redis->7.4.12-alpine-3.25.1-r4.lr-0, router->1.30.9-r0-alpine-3.25.1-r4.lr-0 (#409)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5afce69)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.58.3"></a>
## [v3.58.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.2...v3.58.3) - 2026-12-20



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.4-release.caec709669       |
| backend                      | lightruncom/server                       | 1.99.4-release.caec709669       |
| crons                        | lightruncom/server                       | 1.99.4-release.caec709669       |
| data_streamer                | lightruncom/data-streamer                | 4.124.0-alpine-3.25.1-r3.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.4-release.caec709669       |
| keycloak                     | lightruncom/keycloak                     | 1.99.4-release.caec709669       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.4-release.caec709669       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.2-alpine.lr-4               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.1-r3.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.1-r3.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.4-release.caec709669       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.4-release.caec709669       |
 
 


### Security (6 changes)

- [bump chart-helper->0.3.0-alpine-3.25.1-r3.lr-0, data-streamer->4.124.0-alpine-3.25.1-r3.lr-0, rabbitmq->4.4.2-alpine.lr-4, redis->7.4.12-alpine-3.25.1-r3.lr-0, router->1.30.9-r0-alpine-3.25.1-r3.lr-0 (#407)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ab16153)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r2.lr-0, data-streamer->4.124.0, rabbitmq->4.4.2-alpine.lr-3, redis->7.4.12-alpine-3.25.1-r2.lr-0, router->1.30.9-r0-alpine-3.25.1-r2.lr-0 (#406)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/dccf1b6)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r1.lr-0, data-streamer->4.123.0-alpine-3.25.1-r1.lr-0, rabbitmq->4.4.2-alpine.lr-2, redis->7.4.12-alpine-3.25.1-r1.lr-0, router->1.30.9-r0-alpine-3.25.1-r1.lr-0 (#404)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7fe7b86)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.1-r0.lr-0, data-streamer->4.123.0-alpine-3.25.1-r0.lr-0, rabbitmq->4.4.2-alpine.lr-1, redis->7.4.12-alpine-3.25.1-r0.lr-0, router->1.30.9-r0-alpine-3.25.1-r0.lr-0 (#400)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/021d7e2)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r4.lr-0, data-streamer->4.123.0-alpine-3.25.0-r4.lr-0, rabbitmq->4.4.2-alpine, redis->7.4.12-alpine-3.25.0-r4.lr-0, router->1.30.9-r0-alpine-3.25.0-r4.lr-0 (#398)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c310954)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.25.0-r3.lr-0, data-streamer->4.123.0-alpine-3.25.0-r3.lr-0, rabbitmq->4.4.1-alpine.lr-9, redis->7.4.12-alpine-3.25.0-r3.lr-0, router->1.30.9-r0-alpine-3.25.0-r3.lr-0 (#397)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6be8bee)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.58.2"></a>
## [v3.58.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.1...v3.58.2) - 2026-12-14



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.3-release.f091a8a238       |
| backend                      | lightruncom/server                       | 1.99.3-release.f091a8a238       |
| crons                        | lightruncom/server                       | 1.99.3-release.f091a8a238       |
| data_streamer                | lightruncom/data-streamer                | 4.123.0-alpine-3.25.0-r2.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.3-release.f091a8a238       |
| keycloak                     | lightruncom/keycloak                     | 1.99.3-release.f091a8a238       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.3-release.f091a8a238       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.1-alpine.lr-8               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.0-r2.lr-0    |
| router                       | lightruncom/router                       | 1.30.9-r0-alpine-3.25.0-r2.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.3-release.f091a8a238       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.3-release.f091a8a238       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.25.0-r2.lr-0, data-streamer->4.123.0, rabbitmq->4.4.1-alpine.lr-8, redis->7.4.12-alpine-3.25.0-r2.lr-0, router->1.30.9-r0 (#394)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/88cb8e0)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.58.1"></a>
## [v3.58.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.58.0...v3.58.1) - 2026-12-13



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.3-release.f091a8a238       |
| backend                      | lightruncom/server                       | 1.99.3-release.f091a8a238       |
| crons                        | lightruncom/server                       | 1.99.3-release.f091a8a238       |
| data_streamer                | lightruncom/data-streamer                | 4.122.0-alpine-3.25.0-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.3-release.f091a8a238       |
| keycloak                     | lightruncom/keycloak                     | 1.99.3-release.f091a8a238       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.3-release.f091a8a238       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.1-alpine.lr-7               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.25.0-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.8-r4-alpine-3.25.0-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.3-release.f091a8a238       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.3-release.f091a8a238       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.25.0-r1.lr-0, data-streamer->4.122.0, rabbitmq->4.4.1-alpine.lr-7, redis->7.4.12-alpine-3.25.0-r1.lr-0, router->1.30.8-r4-alpine-3.25.0-r1.lr-0 (#391)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b19fa95)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Added (1 change)

- [runtime-collector-datadog-metrics (3.58) (#387)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/90ab315)
 
 
 
 

 


<a name="v3.58.0"></a>
## [v3.58.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.57.2...v3.58.0) - 2026-12-01



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.99.0-release.2ff7103fb2       |
| backend                      | lightruncom/server                       | 1.99.0-release.2ff7103fb2       |
| crons                        | lightruncom/server                       | 1.99.0-release.2ff7103fb2       |
| data_streamer                | lightruncom/data-streamer                | 4.119.0-alpine-3.24.4-r6.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.99.0-release.2ff7103fb2       |
| keycloak                     | lightruncom/keycloak                     | 1.99.0-release.2ff7103fb2       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.99.0-release.2ff7103fb2       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.1-alpine.lr-3               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r6.lr-0    |
| router                       | lightruncom/router                       | 1.30.8-r0-alpine-3.24.4-r6.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.99.0-release.2ff7103fb2       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.99.0-release.2ff7103fb2       |






 
 


### Security (4 changes)

- [bump chart-helper->0.3.0-alpine-3.24.4-r6.lr-0, data-streamer->4.119.0-alpine-3.24.4-r6.lr-0, rabbitmq->4.4.1-alpine.lr-3, redis->7.4.12-alpine-3.24.4-r6.lr-0, router->1.30.8-r0 (#379)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3f59f0e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r5.lr-0, data-streamer->4.119.0, rabbitmq->4.4.1-alpine.lr-2, redis->7.4.12-alpine-3.24.4-r5.lr-0, router->1.30.7-r0-alpine-3.24.4-r5.lr-0 (#376)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/afa58f8)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r4.lr-0, data-streamer->4.118.0-alpine-3.24.4-r4.lr-0, rabbitmq->4.4.1-alpine.lr-1, redis->7.4.12-alpine-3.24.4-r4.lr-0, router->1.30.7-r0 (#373)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7c76849)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r2.lr-0, data-streamer->4.118.0, rabbitmq->4.4.0-alpine.lr-7, redis->7.4.12-alpine-3.24.4-r2.lr-0, router->1.30.6-r0-alpine-3.24.4-r2.lr-0 (#368)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d2d71f9)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Added (2 changes)

- [collector-pod-discovery-service-for-direct-gRPC (#372)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ee1ad24)
 

- [Gateway-API-support (#365)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5862164)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 


### Documentation (1 change)

- [update-quickstart-docs (#378)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e13026f)


  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.57.2"></a>
## [v3.57.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.57.1...v3.57.2) - 2026-11-22



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.98.1-release.8b6f70afb3       |
| backend                      | lightruncom/server                       | 1.98.1-release.8b6f70afb3       |
| crons                        | lightruncom/server                       | 1.98.1-release.8b6f70afb3       |
| data_streamer                | lightruncom/data-streamer                | 4.118.0-alpine-3.24.4-r4.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.98.1-release.8b6f70afb3       |
| keycloak                     | lightruncom/keycloak                     | 1.98.1-release.8b6f70afb3       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.98.1-release.8b6f70afb3       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.1-alpine.lr-1               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r4.lr-0    |
| router                       | lightruncom/router                       | 1.30.7-r0-alpine-3.24.4-r4.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.98.1-release.8b6f70afb3       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.98.1-release.8b6f70afb3       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.24.4-r4.lr-0, … (#375)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/561cdd8)


  Co-authored-by: prettydevops <103928496+prettydevops@users.noreply.github.com>
  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.57.1"></a>
## [v3.57.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.57.0...v3.57.1) - 2026-11-18



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.98.1-release.8b6f70afb3       |
| backend                      | lightruncom/server                       | 1.98.1-release.8b6f70afb3       |
| crons                        | lightruncom/server                       | 1.98.1-release.8b6f70afb3       |
| data_streamer                | lightruncom/data-streamer                | 4.117.0-alpine-3.24.4-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.98.1-release.8b6f70afb3       |
| keycloak                     | lightruncom/keycloak                     | 1.98.1-release.8b6f70afb3       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.98.1-release.8b6f70afb3       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-6               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.4-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.98.1-release.8b6f70afb3       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.98.1-release.8b6f70afb3       |
 
 
 

 


<a name="v3.57.0"></a>
## [v3.57.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.56.2...v3.57.0) - 2026-11-17



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.98.0-release.16715942cd       |
| backend                      | lightruncom/server                       | 1.98.0-release.16715942cd       |
| crons                        | lightruncom/server                       | 1.98.0-release.16715942cd       |
| data_streamer                | lightruncom/data-streamer                | 4.117.0-alpine-3.24.4-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.98.0-release.16715942cd       |
| keycloak                     | lightruncom/keycloak                     | 1.98.0-release.16715942cd       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.98.0-release.16715942cd       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-6               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.4-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.98.0-release.16715942cd       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.98.0-release.16715942cd       |






 
 


### Security (4 changes)

- [bump chart-helper->0.3.0-alpine-3.24.4-r1.lr-0, data-streamer->4.117.0-alpine-3.24.4-r1.lr-0, rabbitmq->4.4.0-alpine.lr-6, redis->7.4.12-alpine-3.24.4-r1.lr-0, router->1.30.6-r0-alpine-3.24.4-r1.lr-0 (#366)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8e4a8e7)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r0.lr-0, data-streamer->4.117.0, rabbitmq->4.4.0-alpine.lr-5, redis->7.4.12-alpine-3.24.4-r0.lr-0, router->1.30.6-r0-alpine-3.24.4-r0.lr-0 (#364)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b1fcc83)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.3-r3.lr-0, data-streamer->4.116.1-alpine-3.24.3-r3.lr-0, rabbitmq->4.4.0-alpine.lr-4, redis->7.4.12-alpine-3.24.3-r3.lr-0, router->1.30.6-r0-alpine-3.24.3-r3.lr-0 (#361)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4c24c8c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.3-r2.lr-0, data-streamer->4.116.1, rabbitmq->4.4.0-alpine.lr-3, redis->7.4.12-alpine-3.24.3-r2.lr-0, router->1.30.6-r0-alpine-3.24.3-r2.lr-0 (#358)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bf1ac20)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Documentation (1 change)

- [clickhouse-install-recommendation (#360)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c1b9817)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.56.2"></a>
## [v3.56.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.56.1...v3.56.2) - 2026-11-11



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.97.2-release.964b9d0116       |
| backend                      | lightruncom/server                       | 1.97.2-release.964b9d0116       |
| crons                        | lightruncom/server                       | 1.97.2-release.964b9d0116       |
| data_streamer                | lightruncom/data-streamer                | 4.115.1-alpine-3.24.3-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.97.2-release.964b9d0116       |
| keycloak                     | lightruncom/keycloak                     | 1.97.2-release.964b9d0116       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.97.2-release.964b9d0116       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-2               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.3-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.97.2-release.964b9d0116       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.97.2-release.964b9d0116       |
 
 
 

 


<a name="v3.56.1"></a>
## [v3.56.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.56.0...v3.56.1) - 2026-11-09



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.97.1-release.0c57453686       |
| backend                      | lightruncom/server                       | 1.97.1-release.0c57453686       |
| crons                        | lightruncom/server                       | 1.97.1-release.0c57453686       |
| data_streamer                | lightruncom/data-streamer                | 4.115.1-alpine-3.24.3-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.97.1-release.0c57453686       |
| keycloak                     | lightruncom/keycloak                     | 1.97.1-release.0c57453686       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.97.1-release.0c57453686       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-2               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.3-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.97.1-release.0c57453686       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.97.1-release.0c57453686       |
 
 
 

 


<a name="v3.56.0"></a>
## [v3.56.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.7...v3.56.0) - 2026-11-04



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.97.0-release.bf9350fed4       |
| backend                      | lightruncom/server                       | 1.97.0-release.bf9350fed4       |
| crons                        | lightruncom/server                       | 1.97.0-release.bf9350fed4       |
| data_streamer                | lightruncom/data-streamer                | 4.115.1-alpine-3.24.3-r1.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.97.0-release.bf9350fed4       |
| keycloak                     | lightruncom/keycloak                     | 1.97.0-release.bf9350fed4       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.97.0-release.bf9350fed4       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-2               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.3-r1.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r1.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.97.0-release.bf9350fed4       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.97.0-release.bf9350fed4       |






 
 


### Security (4 changes)

- [bump chart-helper->0.3.0-alpine-3.24.3-r1.lr-0, data-streamer->4.115.1-alpine-3.24.3-r1.lr-0, rabbitmq->4.4.0-alpine.lr-2, redis->7.4.12, router->1.30.6-r0-alpine-3.24.3-r1.lr-0 (#355)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/27f5056)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.3-r0.lr-0, data-streamer->4.115.1, rabbitmq->4.4.0-alpine.lr-1, redis->7.4.11-alpine-3.24.3-r0.lr-0, router->1.30.6-r0 (#354)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e2b670c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r8.lr-0, data-streamer->4.114.0-alpine-3.24.2-r8.lr-0, rabbitmq->4.4.0-alpine, redis->7.4.11-alpine-3.24.2-r8.lr-0, router->1.30.4-r1-alpine-3.24.2-r8.lr-0 (#352)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0d98273)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r7.lr-0, data-streamer->4.114.0, rabbitmq->4.3.6-alpine.lr-8, redis->7.4.11-alpine-3.24.2-r7.lr-0, router->1.30.4-r1-alpine-3.24.2-r7.lr-0 (#345)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1bbc297)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Documentation (1 change)

- [fix-diagram (#350)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/277d7db)
 
 
 


### Fixed (1 change)

- [datadog-openmetrics-port-for-multi-port-pods (#348)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d320873)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.55.7"></a>
## [v3.55.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.6...v3.55.7) - 2026-11-19



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.6-release.6e4dc90738       |
| backend                      | lightruncom/server                       | 1.96.6-release.6e4dc90738       |
| crons                        | lightruncom/server                       | 1.96.6-release.6e4dc90738       |
| data_streamer                | lightruncom/data-streamer                | 4.118.0-alpine-3.24.4-r4.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.6-release.6e4dc90738       |
| keycloak                     | lightruncom/keycloak                     | 1.96.6-release.6e4dc90738       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.6-release.6e4dc90738       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.1-alpine.lr-1               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r4.lr-0    |
| router                       | lightruncom/router                       | 1.30.7-r0-alpine-3.24.4-r4.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.6-release.6e4dc90738       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.6-release.6e4dc90738       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.24.4-r4.lr-0, data-streamer->4.118.0-alpine-3.24.4-r4.lr-0, rabbitmq->4.4.1-alpine.lr-1, redis->7.4.12-alpine-3.24.4-r4.lr-0, router->1.30.7-r0 (#374)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a8344f1)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.55.6"></a>
## [v3.55.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.5...v3.55.6) - 2026-11-16



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.5-release.f3682f6a85       |
| backend                      | lightruncom/server                       | 1.96.5-release.f3682f6a85       |
| crons                        | lightruncom/server                       | 1.96.5-release.f3682f6a85       |
| data_streamer                | lightruncom/data-streamer                | 4.118.0-alpine-3.24.4-r2.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.5-release.f3682f6a85       |
| keycloak                     | lightruncom/keycloak                     | 1.96.5-release.f3682f6a85       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.5-release.f3682f6a85       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-7               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r2.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.4-r2.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.5-release.f3682f6a85       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.5-release.f3682f6a85       |
 
 


### Added (1 change)

- [Gateway API support for the Lightrun router (QSR 1.96) (#370)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0b91c92)


  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 


### Security (2 changes)

- [bump chart-helper->0.3.0-alpine-3.24.4-r2.lr-0, data-streamer->4.118.0, rabbitmq->4.4.0-alpine.lr-7, redis->7.4.12-alpine-3.24.4-r2.lr-0, router->1.30.6-r0-alpine-3.24.4-r2.lr-0 (#369)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a84ab9d)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.4-r1.lr-0, data-streamer->4.117.0-alpine-3.24.4-r1.lr-0, rabbitmq->4.4.0-alpine.lr-6, redis->7.4.12-alpine-3.24.4-r1.lr-0, router->1.30.6-r0-alpine-3.24.4-r1.lr-0 (#367)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3770110)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.55.5"></a>
## [v3.55.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.4...v3.55.5) - 2026-11-10



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.5-release.f3682f6a85       |
| backend                      | lightruncom/server                       | 1.96.5-release.f3682f6a85       |
| crons                        | lightruncom/server                       | 1.96.5-release.f3682f6a85       |
| data_streamer                | lightruncom/data-streamer                | 4.117.0-alpine-3.24.4-r0.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.5-release.f3682f6a85       |
| keycloak                     | lightruncom/keycloak                     | 1.96.5-release.f3682f6a85       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.5-release.f3682f6a85       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-5               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r0.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.4-r0.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.5-release.f3682f6a85       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.5-release.f3682f6a85       |
 
 
 

 


<a name="v3.55.4"></a>
## [v3.55.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.3...v3.55.4) - 2026-11-09



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.4-release.9fb1e9f540       |
| backend                      | lightruncom/server                       | 1.96.4-release.9fb1e9f540       |
| crons                        | lightruncom/server                       | 1.96.4-release.9fb1e9f540       |
| data_streamer                | lightruncom/data-streamer                | 4.117.0-alpine-3.24.4-r0.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.4-release.9fb1e9f540       |
| keycloak                     | lightruncom/keycloak                     | 1.96.4-release.9fb1e9f540       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.4-release.9fb1e9f540       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-5               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.4-r0.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.4-r0.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.4-release.9fb1e9f540       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.4-release.9fb1e9f540       |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.24.4-r0.lr-0, data-streamer->4.117.0, rabbitmq->4.4.0-alpine.lr-5, redis->7.4.12-alpine-3.24.4-r0.lr-0, router->1.30.6-r0-alpine-3.24.4-r0.lr-0 (#363)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/add9175)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.55.3"></a>
## [v3.55.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.2...v3.55.3) - 2026-11-05



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.3-release.a1acc55363       |
| backend                      | lightruncom/server                       | 1.96.3-release.a1acc55363       |
| crons                        | lightruncom/server                       | 1.96.3-release.a1acc55363       |
| data_streamer                | lightruncom/data-streamer                | 4.116.1-alpine-3.24.3-r3.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.3-release.a1acc55363       |
| keycloak                     | lightruncom/keycloak                     | 1.96.3-release.a1acc55363       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.3-release.a1acc55363       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-4               |
| redis                        | lightruncom/redis                        | 7.4.12-alpine-3.24.3-r3.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r3.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.3-release.a1acc55363       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.3-release.a1acc55363       |
 
 


### Security (3 changes)

- [bump chart-helper->0.3.0-alpine-3.24.3-r3.lr-0, data-streamer->4.116.1-alpine-3.24.3-r3.lr-0, rabbitmq->4.4.0-alpine.lr-4, redis->7.4.12-alpine-3.24.3-r3.lr-0, router->1.30.6-r0-alpine-3.24.3-r3.lr-0 (#362)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b992b07)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.3-r2.lr-0, data-streamer->4.116.1, rabbitmq->4.4.0-alpine.lr-3, redis->7.4.12-alpine-3.24.3-r2.lr-0, router->1.30.6-r0-alpine-3.24.3-r2.lr-0 (#359)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ad47ce4)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.3-r1.lr-0, data-streamer->4.115.1-alpine-3.24.3-r1.lr-0, rabbitmq->4.4.0-alpine.lr-2, redis->7.4.12, router->1.30.6-r0-alpine-3.24.3-r1.lr-0 (#356)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8714c1e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.55.2"></a>
## [v3.55.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.1...v3.55.2) - 2026-10-26



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.2-release.d984dbd316       |
| backend                      | lightruncom/server                       | 1.96.2-release.d984dbd316       |
| crons                        | lightruncom/server                       | 1.96.2-release.d984dbd316       |
| data_streamer                | lightruncom/data-streamer                | 4.115.1-alpine-3.24.3-r0.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.2-release.d984dbd316       |
| keycloak                     | lightruncom/keycloak                     | 1.96.2-release.d984dbd316       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.2-release.d984dbd316       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-1               |
| redis                        | lightruncom/redis                        | 7.4.11-alpine-3.24.3-r0.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r0.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.2-release.d984dbd316       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.2-release.d984dbd316       |
 
 
 

 


<a name="v3.55.1"></a>
## [v3.55.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.55.0...v3.55.1) - 2026-10-26



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.1-release.5b53ee92e2       |
| backend                      | lightruncom/server                       | 1.96.1-release.5b53ee92e2       |
| crons                        | lightruncom/server                       | 1.96.1-release.5b53ee92e2       |
| data_streamer                | lightruncom/data-streamer                | 4.115.1-alpine-3.24.3-r0.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.1-release.5b53ee92e2       |
| keycloak                     | lightruncom/keycloak                     | 1.96.1-release.5b53ee92e2       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.1-release.5b53ee92e2       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.4.0-alpine.lr-1               |
| redis                        | lightruncom/redis                        | 7.4.11-alpine-3.24.3-r0.lr-0    |
| router                       | lightruncom/router                       | 1.30.6-r0-alpine-3.24.3-r0.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.1-release.5b53ee92e2       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.1-release.5b53ee92e2       |
 
 


### Security (2 changes)

- [bump chart-helper->0.3.0-alpine-3.24.3-r0.lr-0, data-streamer->4.115.1, rabbitmq->4.4.0-alpine.lr-1, redis->7.4.11-alpine-3.24.3-r0.lr-0, router->1.30.6-r0 (#353)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5debc8c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r8.lr-0, data-streamer->4.114.0-alpine-3.24.2-r8.lr-0, rabbitmq->4.4.0-alpine, redis->7.4.11-alpine-3.24.2-r8.lr-0, router->1.30.4-r1-alpine-3.24.2-r8.lr-0 (#351)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/44beb9a)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Fixed (1 change)

- [datadog-openmetrics-port-for-multi-port-pods (#349)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b86a7b6)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.55.0"></a>
## [v3.55.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.54.0...v3.55.0) - 2026-10-20



### Versions

| Service                      | Repository                               | Tag                             |
|------------------------------|------------------------------------------|---------------------------------|
| artifacts                    | lightruncom/artifacts                    | 1.96.0-release.9c68411b76       |
| backend                      | lightruncom/server                       | 1.96.0-release.9c68411b76       |
| crons                        | lightruncom/server                       | 1.96.0-release.9c68411b76       |
| data_streamer                | lightruncom/data-streamer                | 4.113.1-alpine-3.24.2-r6.lr-0   |
| frontend                     | lightruncom/webapp                       | 1.96.0-release.9c68411b76       |
| keycloak                     | lightruncom/keycloak                     | 1.96.0-release.9c68411b76       |
| mysql                        | mysql                                    | 8.4.10                          |
| privacy_filter               | lightruncom/privacy-filter               | 1.96.0-release.9c68411b76       |
| rabbitmq                     | lightruncom/rabbitmq                     | 4.3.6-alpine.lr-7               |
| redis                        | lightruncom/redis                        | 7.4.11-alpine-3.24.2-r6.lr-0    |
| router                       | lightruncom/router                       | 1.30.4-r1-alpine-3.24.2-r6.lr-0 |
| runtime_collector            | lightruncom/runtime-collector            | 1.96.0-release.9c68411b76       |
| runtime_collector_migrations | lightruncom/runtime-collector-migrations | 1.96.0-release.9c68411b76       |


 
 


### Changed (2 changes)

- [allow-multiple-runtime-collector-consumers (#344)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ae116ee)
 

- [increase ClickHouse default memory to 4Gi (#332)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/54e21cb)
 
 
 


### Documentation (1 change)

- [privacy-filter (#343)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a731786)
 
 
 


### Security (3 changes)

- [bump chart-helper->0.3.0-alpine-3.24.2-r6.lr-0, data-streamer->4.113.1, rabbitmq->4.3.6-alpine.lr-7, redis->7.4.11-alpine-3.24.2-r6.lr-0, router->1.30.4-r1-alpine-3.24.2-r6.lr-0 (#341)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/61ab051)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r5.lr-0, data-streamer->4.113.0, rabbitmq->4.3.6-alpine.lr-6, redis->7.4.11-alpine-3.24.2-r5.lr-0, router->1.30.4-r1-alpine-3.24.2-r5.lr-0 (#337)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d568738)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r4.lr-0, data-streamer->4.112.0, rabbitmq->4.3.6-alpine.lr-5, redis->7.4.11-alpine-3.24.2-r4.lr-0, router->1.30.4-r1-alpine-3.24.2-r4.lr-0 (#335)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/13c33c4)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Added (5 changes)

- [opt-in RabbitMQ management statistics (#340)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3873752)
 

- [useJsonLogFormat-to-runtime-collector (#339)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8ed1461)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>
 

- [privacy-filter-service (#249)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/be1d8c7)
 

- [overrideServerExternalHost-and-port (#334)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0916c3d)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 

- [runtime-collector-component (#257)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5fbb9e7)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Cursor <cursoragent@cursor.com>
  Co-authored-by: Claude Sonnet 5 <noreply@anthropic.com>
  Co-authored-by: Dmitrii <dvkovner@gmail.com>
  Co-authored-by: Michael Yoffe <295954+myoffe@users.noreply.github.com>
  Co-authored-by: prettydevops <103928496+prettydevops@users.noreply.github.com>
  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
  Co-authored-by: PrettyDevops <devopsdevops@lightrun.com>
  Co-authored-by: yonik-lr <yonik@lightrun.com>
 
 
 


### Fixed (1 change)

- [add startup probe to runtime collector (#330)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/00fc090)


  Co-authored-by: Tal Levy <tal@LTR132.local>
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
 
 
 
 

 


<a name="v3.54.0"></a>
## [v3.54.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.53.0...v3.54.0) - 2026-10-06



### Versions

| Service       | Repository                | Tag                             |
|---------------|---------------------------|---------------------------------|
| artifacts     | lightruncom/artifacts     | 1.95.0-release.72a147fd69       |
| backend       | lightruncom/server        | 1.95.0-release.72a147fd69       |
| crons         | lightruncom/server        | 1.95.0-release.72a147fd69       |
| data_streamer | lightruncom/data-streamer | 4.111.0-alpine-3.24.2-r2.lr-0   |
| frontend      | lightruncom/webapp        | 1.95.0-release.72a147fd69       |
| keycloak      | lightruncom/keycloak      | 1.95.0-release.72a147fd69       |
| mysql         | mysql                     | 8.4.10                          |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.6-alpine.lr-3               |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.2-r2.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.2-r2.lr-0 |


 
 


### Security (3 changes)

- [bump chart-helper->0.3.0-alpine-3.24.2-r2.lr-0, data-streamer->4.111.0, rabbitmq->4.3.6-alpine.lr-3, redis->7.4.11-alpine-3.24.2-r2.lr-0, router->1.30.4-r1-alpine-3.24.2-r2.lr-0 (#321)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/192e6fb)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r1.lr-0, data-streamer->4.110.0-alpine-3.24.2-r1.lr-0, rabbitmq->4.3.6-alpine.lr-2, redis->7.4.11-alpine-3.24.2-r1.lr-0, router->1.30.4-r1-alpine-3.24.2-r1.lr-0 (#318)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4f29141)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.2-r0.lr-0, data-streamer->4.110.0, rabbitmq->4.3.6-alpine.lr-1, redis->7.4.11-alpine-3.24.2-r0.lr-0, router->1.30.4-r1-alpine-3.24.2-r0.lr-0 (#317)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e46ccb1)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.53.0"></a>
## [v3.53.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.52.0...v3.53.0) - 2026-09-27



### Versions

| Service       | Repository                | Tag                              |
|---------------|---------------------------|----------------------------------|
| artifacts     | lightruncom/artifacts     | 1.94.0-release.ca7f103590        |
| backend       | lightruncom/server        | 1.94.0-release.ca7f103590        |
| crons         | lightruncom/server        | 1.94.0-release.ca7f103590        |
| data_streamer | lightruncom/data-streamer | 4.109.0-alpine-3.24.1-r18.lr-0   |
| frontend      | lightruncom/webapp        | 1.94.0-release.ca7f103590        |
| keycloak      | lightruncom/keycloak      | 1.94.0-release.ca7f103590        |
| mysql         | mysql                     | 8.4.10                           |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.6-alpine.lr-0                |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.1-r18.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.1-r18.lr-0 |


 
 


### Security (4 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r18.lr-0, data-streamer->4.109.0-alpine-3.24.1-r18.lr-0, rabbitmq->4.3.6-alpine, redis->7.4.11-alpine-3.24.1-r18.lr-0, router->1.30.4-r1-alpine-3.24.1-r18.lr-0 (#315)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8d41abf)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r17.lr-0, data-streamer->4.109.0, rabbitmq->4.3.5-alpine.lr-8, redis->7.4.11-alpine-3.24.1-r17.lr-0, router->1.30.4-r1-alpine-3.24.1-r17.lr-0 (#296)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/207e1cf)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r16.lr-0, data-streamer->4.108.0-alpine-3.24.1-r16.lr-0, rabbitmq->4.3.5-alpine.lr-7, redis->7.4.11-alpine-3.24.1-r16.lr-0, router->1.30.4-r1-alpine-3.24.1-r16.lr-0 (#293)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/37ef0df)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r15.lr-0, data-streamer->4.108.0, rabbitmq->4.3.5-alpine.lr-6, redis->7.4.11-alpine-3.24.1-r15.lr-0, router->1.30.4-r1-alpine-3.24.1-r15.lr-0 (#290)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/22f4a5a)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.52.0"></a>
## [v3.52.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.51.0...v3.52.0) - 2026-09-08



### Versions

| Service       | Repository                | Tag                              |
|---------------|---------------------------|----------------------------------|
| artifacts     | lightruncom/artifacts     | 1.93.1-release.f7506fc70c        |
| backend       | lightruncom/server        | 1.93.1-release.f7506fc70c        |
| crons         | lightruncom/server        | 1.93.1-release.f7506fc70c        |
| data_streamer | lightruncom/data-streamer | 4.107.2-alpine-3.24.1-r14.lr-0   |
| frontend      | lightruncom/webapp        | 1.93.1-release.f7506fc70c        |
| keycloak      | lightruncom/keycloak      | 1.93.1-release.f7506fc70c        |
| mysql         | mysql                     | 8.4.10                           |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.5-alpine.lr-5                |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.1-r14.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.1-r14.lr-0 |


 
 


### Security (5 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r14.lr-0, data-streamer->4.107.2-alpine-3.24.1-r14.lr-0, rabbitmq->4.3.5-alpine.lr-5, redis->7.4.11-alpine-3.24.1-r14.lr-0, router->1.30.4-r1-alpine-3.24.1-r14.lr-0 (#288)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b38f73c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r13.lr-0, data-streamer->4.107.2, rabbitmq->4.3.5-alpine.lr-4, redis->7.4.11-alpine-3.24.1-r13.lr-0, router->1.30.4-r1-alpine-3.24.1-r13.lr-0 (#282)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d8dff03)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r12.lr-0, data-streamer->4.107.1, rabbitmq->4.3.5-alpine.lr-3, redis->7.4.11-alpine-3.24.1-r12.lr-0, router->1.30.4-r1-alpine-3.24.1-r12.lr-0 (#280)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a48d0d7)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r11.lr-0, data-streamer->4.106.0-alpine-3.24.1-r11.lr-0, rabbitmq->4.3.5-alpine.lr-2, redis->7.4.11-alpine-3.24.1-r11.lr-0, router->1.30.4-r1-alpine-3.24.1-r11.lr-0 (#277)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/78fb051)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r10.lr-0, data-streamer->4.106.0, rabbitmq->4.3.5-alpine.lr-1, redis->7.4.11-alpine-3.24.1-r10.lr-0, router->1.30.4-r1-alpine-3.24.1-r10.lr-0 (#274)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8420a31)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Fixed (1 change)

- [validation-pipeline (#285)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/71efe9f)
 
 
 


### Added (1 change)

- [retry-to-ci (#276)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/03ec4c4)
 
 
 
 

 


<a name="v3.51.0"></a>
## [v3.51.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.50.0...v3.51.0) - 2026-08-25



### Versions

| Service       | Repository                | Tag                             |
|---------------|---------------------------|---------------------------------|
| artifacts     | lightruncom/artifacts     | 1.92.0-release.efbba77e8a       |
| backend       | lightruncom/server        | 1.92.0-release.efbba77e8a       |
| crons         | lightruncom/server        | 1.92.0-release.efbba77e8a       |
| data_streamer | lightruncom/data-streamer | 4.105.0-alpine-3.24.1-r9.lr-0   |
| frontend      | lightruncom/webapp        | 1.92.0-release.efbba77e8a       |
| keycloak      | lightruncom/keycloak      | 1.92.0-release.efbba77e8a       |
| mysql         | mysql                     | 8.4.10                          |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.5-alpine.lr-0               |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.1-r9.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.1-r9.lr-0 |


 
 


### Added (1 change)

- [nodeSelector-overrides (#269)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0d04701)
 
 
 


### Security (3 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r8.lr-0, data-streamer->4.105.0, rabbitmq->4.3.4-alpine.lr-4, redis->7.4.10-alpine-3.24.1-r8.lr-0, router->1.30.4-r1-alpine-3.24.1-r8.lr-0 (#267)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/24c1841)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r7.lr-0, data-streamer->4.104.0-alpine-3.24.1-r7.lr-0, rabbitmq->4.3.4-alpine.lr-3, redis->7.4.10-alpine-3.24.1-r7.lr-0, router->1.30.4-r1-alpine-3.24.1-r7.lr-0 (#263)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/147009a)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r6.lr-0, data-streamer->4.104.0, rabbitmq->4.3.4-alpine.lr-2, redis->7.4.10-alpine-3.24.1-r6.lr-0, router->1.30.4-r1-alpine-3.24.1-r6.lr-0 (#260)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b857e5f)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.50.0"></a>
## [v3.50.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.49.0...v3.50.0) - 2026-08-11



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.91.0-release.943266f167       |
| backend       | 1.91.0-release.943266f167       |
| crons         | 1.91.0-release.943266f167       |
| data_streamer | 4.103.1-alpine-3.24.1-r5.lr-0   |
| frontend      | 1.91.0-release.943266f167       |
| keycloak      | 1.91.0-release.943266f167       |
| mysql         | 8.4.10                          |
| rabbitmq      | 4.3.4-alpine.lr-1               |
| redis         | 7.4.10-alpine-3.24.1-r5.lr-0    |
| router        | 1.30.4-r1-alpine-3.24.1-r5.lr-0 |


 
 


### Security (2 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r5.lr-0, data-streamer->4.103.1, rabbitmq->4.3.4-alpine.lr-1, redis->7.4.10-alpine-3.24.1-r5.lr-0, router->1.30.4-r1-alpine-3.24.1-r5.lr-0 (#258)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5289ed3)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r4.lr-0, data-streamer->4.102.0, rabbitmq->4.3.4-alpine, redis->7.4.10, router->1.30.4-r1 (#256)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ef90aed)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Changed (1 change)

- [mysql-8.4.10-default-values (#253)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3729ae7)
 
 
 


### Added (2 changes)

- [support-topologySpreadConstraints-and-pdb (#254)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/db88307)
 

- [dumps-persistence-pvc (#252)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/eb9202b)


  Co-authored-by: Tal Levy <tal@LTR132.local>
 
 
 
 

 


<a name="v3.49.0"></a>
## [v3.49.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.48.3...v3.49.0) - 2026-07-28



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.90.0-release.abffdfb689       |
| backend       | 1.90.0-release.abffdfb689       |
| crons         | 1.90.0-release.abffdfb689       |
| data_streamer | 4.101.0-alpine-3.24.1-r3.lr-0   |
| frontend      | 1.90.0-release.abffdfb689       |
| keycloak      | 1.90.0-release.abffdfb689       |
| mysql         | 8.4.7                           |
| rabbitmq      | 4.3.3-alpine.lr-1               |
| redis         | 7.4.9-alpine-3.24.1-r3.lr-0     |
| router        | 1.30.4-r0-alpine-3.24.1-r3.lr-0 |


 
 


### Security (3 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r3.lr-0, data-streamer->4.101.0-alpine-3.24.1-r3.lr-0, rabbitmq->4.3.3-alpine.lr-1, redis->7.4.9-alpine-3.24.1-r3.lr-0, router->1.30.4-r0-alpine-3.24.1-r3.lr-0 (#251)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c22b653)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r2.lr-0, data-streamer->4.101.0, rabbitmq->4.3.3-alpine, redis->7.4.9-alpine-3.24.1-r2.lr-0, router->1.30.4-r0 (#247)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/da05e7e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#246)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3aaa63b)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.48.3"></a>
## [v3.48.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.48.2...v3.48.3) - 2026-09-22



### Versions

| Service       | Repository                | Tag                              |
|---------------|---------------------------|----------------------------------|
| artifacts     | lightruncom/artifacts     | 1.89.3-release.cd584c9d61        |
| backend       | lightruncom/server        | 1.89.3-release.cd584c9d61        |
| crons         | lightruncom/server        | 1.89.3-release.cd584c9d61        |
| data_streamer | lightruncom/data-streamer | 4.109.0-alpine-3.24.1-r17.lr-0   |
| frontend      | lightruncom/webapp        | 1.89.3-release.cd584c9d61        |
| keycloak      | lightruncom/keycloak      | 1.89.3-release.cd584c9d61        |
| mysql         | mysql                     | 8.4.7                            |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.5-alpine.lr-8                |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.1-r17.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.1-r17.lr-0 |
 
 


### Security (1 change)

- [bump chart-helper->0.3.0-alpine-3.24.1-r17.lr-0, data-streamer->4.109.0, rabbitmq->4.3.5-alpine.lr-8, redis->7.4.11-alpine-3.24.1-r17.lr-0, router->1.30.4-r1-alpine-3.24.1-r17.lr-0 (#297)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ff6a966)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.48.2"></a>
## [v3.48.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.48.1...v3.48.2) - 2026-09-12



### Versions

| Service       | Repository                | Tag                              |
|---------------|---------------------------|----------------------------------|
| artifacts     | lightruncom/artifacts     | 1.89.2-release.df2d19fc9b        |
| backend       | lightruncom/server        | 1.89.2-release.df2d19fc9b        |
| crons         | lightruncom/server        | 1.89.2-release.df2d19fc9b        |
| data_streamer | lightruncom/data-streamer | 4.108.0-alpine-3.24.1-r16.lr-0   |
| frontend      | lightruncom/webapp        | 1.89.2-release.df2d19fc9b        |
| keycloak      | lightruncom/keycloak      | 1.89.2-release.df2d19fc9b        |
| mysql         | mysql                     | 8.4.7                            |
| rabbitmq      | lightruncom/rabbitmq      | 4.3.5-alpine.lr-7                |
| redis         | lightruncom/redis         | 7.4.11-alpine-3.24.1-r16.lr-0    |
| router        | lightruncom/router        | 1.30.4-r1-alpine-3.24.1-r16.lr-0 |
 
 


### Security (9 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r16.lr-0, data-streamer->4.108.0-alpine-3.24.1-r16.lr-0, rabbitmq->4.3.5-alpine.lr-7, redis->7.4.11-alpine-3.24.1-r16.lr-0, router->1.30.4-r1-alpine-3.24.1-r16.lr-0 (#294)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8dd775c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r15.lr-0, data-streamer->4.108.0, rabbitmq->4.3.5-alpine.lr-6, redis->7.4.11-alpine-3.24.1-r15.lr-0, router->1.30.4-r1-alpine-3.24.1-r15.lr-0 (#289)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d685892)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r14.lr-0, data-streamer->4.107.2-alpine-3.24.1-r14.lr-0, rabbitmq->4.3.5-alpine.lr-5, redis->7.4.11-alpine-3.24.1-r14.lr-0, router->1.30.4-r1-alpine-3.24.1-r14.lr-0 (#287)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bf89790)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r13.lr-0, data-streamer->4.107.2, rabbitmq->4.3.5-alpine.lr-4, redis->7.4.11-alpine-3.24.1-r13.lr-0, router->1.30.4-r1-alpine-3.24.1-r13.lr-0 (#281)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e4cea0c)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r12.lr-0, data-streamer->4.107.1, rabbitmq->4.3.5-alpine.lr-3, redis->7.4.11-alpine-3.24.1-r12.lr-0, router->1.30.4-r1-alpine-3.24.1-r12.lr-0 (#279)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e6088c5)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r11.lr-0, data-streamer->4.106.0-alpine-3.24.1-r11.lr-0, rabbitmq->4.3.5-alpine.lr-2, redis->7.4.11-alpine-3.24.1-r11.lr-0, router->1.30.4-r1-alpine-3.24.1-r11.lr-0 (#278)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a50fd6e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r10.lr-0, data-streamer->4.106.0, rabbitmq->4.3.5-alpine.lr-1, redis->7.4.11-alpine-3.24.1-r10.lr-0, router->1.30.4-r1-alpine-3.24.1-r10.lr-0 (#275)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a209052)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r8.lr-0, data-streamer->4.105.0, rabbitmq->4.3.4-alpine.lr-4, redis->7.4.10-alpine-3.24.1-r8.lr-0, router->1.30.4-r1-alpine-3.24.1-r8.lr-0 (#266)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/cbf0593)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r7.lr-0, data-streamer->4.104.0-alpine-3.24.1-r7.lr-0, rabbitmq->4.3.4-alpine.lr-3, redis->7.4.10-alpine-3.24.1-r7.lr-0, router->1.30.4-r1-alpine-3.24.1-r7.lr-0 (#264)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/63cfe0b)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.48.1"></a>
## [v3.48.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.48.0...v3.48.1) - 2026-08-10



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.89.1-release.6663bd9774       |
| backend       | 1.89.1-release.6663bd9774       |
| crons         | 1.89.1-release.6663bd9774       |
| data_streamer | 4.104.0-alpine-3.24.1-r6.lr-0   |
| frontend      | 1.89.1-release.6663bd9774       |
| keycloak      | 1.89.1-release.6663bd9774       |
| mysql         | 8.4.7                           |
| rabbitmq      | 4.3.4-alpine.lr-2               |
| redis         | 7.4.10-alpine-3.24.1-r6.lr-0    |
| router        | 1.30.4-r1-alpine-3.24.1-r6.lr-0 |
 
 


### Security (5 changes)

- [bump chart-helper->0.3.0-alpine-3.24.1-r6.lr-0, data-streamer->4.104.0, rabbitmq->4.3.4-alpine.lr-2, redis->7.4.10-alpine-3.24.1-r6.lr-0, router->1.30.4-r1-alpine-3.24.1-r6.lr-0 (#261)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d8e5c20)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r5.lr-0, data-streamer->4.103.1, rabbitmq->4.3.4-alpine.lr-1, redis->7.4.10-alpine-3.24.1-r5.lr-0, router->1.30.4-r1-alpine-3.24.1-r5.lr-0 (#259)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c3c04ee)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r4.lr-0, data-streamer->4.102.0, rabbitmq->4.3.4-alpine, redis->7.4.10, router->1.30.4-r1 (#255)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9e8c0f0)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r3.lr-0, data-streamer->4.101.0-alpine-3.24.1-r3.lr-0, rabbitmq->4.3.3-alpine.lr-1, redis->7.4.9-alpine-3.24.1-r3.lr-0, router->1.30.4-r0-alpine-3.24.1-r3.lr-0 (#250)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0aa8492)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump chart-helper->0.3.0-alpine-3.24.1-r2.lr-0, data-streamer->4.101.0, rabbitmq->4.3.3-alpine, redis->7.4.9-alpine-3.24.1-r2.lr-0, router->1.30.4-r0 (#248)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5fed28e)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 
 

 


<a name="v3.48.0"></a>
## [v3.48.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.47.0...v3.48.0) - 2026-07-15



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.89.0-release.5e359bc7f9       |
| backend       | 1.89.0-release.5e359bc7f9       |
| crons         | 1.89.0-release.5e359bc7f9       |
| data_streamer | 4.97.0-alpine-3.24.1-r0.lr-0    |
| frontend      | 1.89.0-release.5e359bc7f9       |
| keycloak      | 1.89.0-release.5e359bc7f9       |
| mysql         | 8.4.7                           |
| rabbitmq      | 4.3.2-alpine.lr-0               |
| redis         | 7.4.9-alpine-3.24.1-r0.lr-0     |
| router        | 1.30.3-r0-alpine-3.24.1-r0.lr-0 |


 
 


### Changed (2 changes)

- [Make p12-creator and KEYSTORE_PATH conditional on internal_tls.enabled (#244)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0b0321a)


  Co-authored-by: eliranb <eliranb@lightrun.com>
  Co-authored-by: yonik-lr <yonik@lightrun.com>
 

- [make-router-return-plain-error-responses-for-mcp-and-debuggees (#242)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e4af335)
 
 
 


### Added (2 changes)

- [pinned-cert-hash-creator (#236)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1940646)


  Co-authored-by: eliranb <eliranb@lightrun.com>
  Co-authored-by: yonik-lr <yonik@lightrun.com>
 

- [pin-async-profiler-chart-helper-image-instead-of-using-latest (#243)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8af1cc7)
 
 
 
 

 


<a name="v3.47.0"></a>
## [v3.47.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.46.0...v3.47.0) - 2026-06-30



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.88.0-release.6ea3172969       |
| backend       | 1.88.0-release.6ea3172969       |
| crons         | 1.88.0-release.6ea3172969       |
| data_streamer | 4.97.0-alpine-3.24.1-r0.lr-0    |
| frontend      | 1.88.0-release.6ea3172969       |
| keycloak      | 1.88.0-release.6ea3172969       |
| mysql         | 8.4.7                           |
| rabbitmq      | 4.3.2-alpine.lr-0               |
| redis         | 7.4.9-alpine-3.24.1-r0.lr-0     |
| router        | 1.30.3-r0-alpine-3.24.1-r0.lr-0 |


 
 


### Security (2 changes)

- [bump-chart-tags (#240)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/10a7c88)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#238)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/465eb46)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Fixed (1 change)

- [pipeline-fix-api (#237)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/11907d5)
 
 
 
 

 


<a name="v3.46.0"></a>
## [v3.46.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.45.1...v3.46.0) - 2026-06-21



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.87.0-release.40402dbc1b       |
| backend       | 1.87.0-release.40402dbc1b       |
| crons         | 1.87.0-release.40402dbc1b       |
| data_streamer | 4.95.0-alpine-3.23.4-r5.lr-0    |
| frontend      | 1.87.0-release.40402dbc1b       |
| keycloak      | 1.87.0-release.40402dbc1b       |
| mysql         | 8.4.7                           |
| rabbitmq      | 4.0.9-alpine.lr-3               |
| redis         | 7.2.14-alpine-3.23.4-r5.lr-0    |
| router        | 1.28.3-r3-alpine-3.23.4-r5.lr-0 |




 
 


### Security (5 changes)

- [bump-chart-tags (#235)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a136bde)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#234)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e95f0b6)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#233)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/32db872)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#232)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8ec2dd0)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#231)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6ba2fbc)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 
 
 


### Changed (2 changes)

- [make-keycloak-trust-self-signed-certs-in-generate-mode (#228)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1de2a4f)


  Co-authored-by: Eliran B <eliranb@lightrun.com>
 

- [automate-k8s-versions-test (#227)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5fa2cd3)
 
 
 
 

 


<a name="v3.45.1"></a>
## [v3.45.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.45.0...v3.45.1) - 2026-06-07



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.86.1-release.65e47d7a04    |
| backend       | 1.86.1-release.65e47d7a04    |
| crons         | 1.86.1-release.65e47d7a04    |
| data_streamer | 4.91.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.86.1-release.65e47d7a04    |
| keycloak      | 1.86.1-release.65e47d7a04    |
| mysql         | 8.4.7                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |
 
 
 

 


<a name="v3.45.0"></a>
## [v3.45.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.44.0...v3.45.0) - 2026-06-03



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.86.0-release.2b657627ef    |
| backend       | 1.86.0-release.2b657627ef    |
| crons         | 1.86.0-release.2b657627ef    |
| data_streamer | 4.91.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.86.0-release.2b657627ef    |
| keycloak      | 1.86.0-release.2b657627ef    |
| mysql         | 8.4.7                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |


 
 
 

 


<a name="v3.44.0"></a>
## [v3.44.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.43.3...v3.44.0) - 2026-05-19



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.85.0-release.d668a8b10f    |
| backend       | 1.85.0-release.d668a8b10f    |
| crons         | 1.85.0-release.d668a8b10f    |
| data_streamer | 4.91.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.85.0-release.d668a8b10f    |
| keycloak      | 1.85.0-release.d668a8b10f    |
| mysql         | 8.4.7                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |




 
 


### Security (2 changes)

- [updating-data-streamer-base-image-to-4.91.0 (#221)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/662422d)
 

- [updating-data-streamer-base-image-to-4.90.2 (#218)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e3f1f3c)
 
 
 


### Changed (1 change)

- [bump-mysql-to-8-4-7 (#222)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2c0f19d)
 
 
 


### Fixed (1 change)

- [cve-2026-31789-main (#216)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ecae00c)


  Co-authored-by: Tal Levy <tal@LTR132.local>
 
 
 
 

 


<a name="v3.43.3"></a>
## [v3.43.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.43.2...v3.43.3) - 2026-06-23



### Versions

| Image         | Tag                             |
|---------------|---------------------------------|
| artifacts     | 1.84.4-release.7bf8e0b379       |
| backend       | 1.84.4-release.7bf8e0b379       |
| crons         | 1.84.4-release.7bf8e0b379       |
| data_streamer | 4.97.0-alpine-3.24.1-r0.lr-0    |
| frontend      | 1.84.4-release.7bf8e0b379       |
| keycloak      | 1.84.4-release.7bf8e0b379       |
| mysql         | 8.4.3                           |
| rabbitmq      | 4.3.2-alpine.lr-0               |
| redis         | 7.4.9-alpine-3.24.1-r0.lr-0     |
| router        | 1.30.3-r0-alpine-3.24.1-r0.lr-0 |
 
 


### Security (2 changes)

- [bump-chart-tags (#240)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5b6e131)


  Co-authored-by: cascade-bot <cascade-bot@lightrun.com>
 

- [bump-chart-tags (#239)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9d5ebca)


  Co-authored-by: Cursor <cursoragent@cursor.com>
 
 
 
 

 


<a name="v3.43.2"></a>
## [v3.43.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.43.1...v3.43.2) - 2026-06-11



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.84.3-release.c70efd6ea9    |
| backend       | 1.84.3-release.c70efd6ea9    |
| crons         | 1.84.3-release.c70efd6ea9    |
| data_streamer | 4.91.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.84.3-release.c70efd6ea9    |
| keycloak      | 1.84.3-release.c70efd6ea9    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |
 
 
 

 


<a name="v3.43.1"></a>
## [v3.43.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.43.0...v3.43.1) - 2026-05-17



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.84.0-release.5fd758b19a    |
| backend       | 1.84.0-release.5fd758b19a    |
| crons         | 1.84.0-release.5fd758b19a    |
| data_streamer | 4.91.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.84.0-release.5fd758b19a    |
| keycloak      | 1.84.0-release.5fd758b19a    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |
 
 


### Security (1 change)

- [updating-data-streamer-base-image-to-4.91.0 (#224)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9c9f418)
 
 
 
 

 


<a name="v3.43.0"></a>
## [v3.43.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.42.0...v3.43.0) - 2026-05-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.84.0-release.5fd758b19a    |
| backend       | 1.84.0-release.5fd758b19a    |
| crons         | 1.84.0-release.5fd758b19a    |
| data_streamer | 4.88.0-alpine-3.23.0-r4.lr-0 |
| frontend      | 1.84.0-release.5fd758b19a    |
| keycloak      | 1.84.0-release.5fd758b19a    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-3            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |


 
 


### Fixed (2 changes)

- [cve-2026-31789-SQR (#217)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/36587fd)


  Co-authored-by: Tal Levy <tal@LTR132.local>
 

- [public-api-bug-returns-html-page-instead-of-json-error-response (#207)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/182c47f)
 
 
 


### Documentation (2 changes)

- [nginx-migration (#215)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3f3dc08)
 

- [improved-for-alb-controller (#214)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/86e5362)
 
 
 


### Added (1 change)

- [provide-a-way-to-pass-several-certificates-public-keys-in-chart-to-server (#210)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/531914b)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Changed (1 change)

- [bump-data-streamer-to-4-88 (#211)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/65db86b)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.42.0"></a>
## [v3.42.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.41.0...v3.42.0) - 2026-04-26



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.83.0-release.5acb08030a    |
| backend       | 1.83.0-release.5acb08030a    |
| crons         | 1.83.0-release.5acb08030a    |
| data_streamer | 4.84.0-alpine-3.23.0-r4.lr-0 |
| frontend      | 1.83.0-release.5acb08030a    |
| keycloak      | 1.83.0-release.5acb08030a    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |


 
 


### Changed (2 changes)

- [alpine-r4-lightrun-services (#208)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8739963)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 

- [mysql-image-tag-to-8.4.3 (#203)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0d70456)
 
 
 


### Documentation (1 change)

- [updated-with-new-mysql-supported-version (#206)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/95dc3e4)
 
 
 
 

 


<a name="v3.41.0"></a>
## [v3.41.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.40.0...v3.41.0) - 2026-04-12



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.82.0-release.5fac04bbed    |
| backend       | 1.82.0-release.5fac04bbed    |
| crons         | 1.82.0-release.5fac04bbed    |
| data_streamer | 4.84.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.82.0-release.5fac04bbed    |
| keycloak      | 1.82.0-release.5fac04bbed    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |




 
 


### Changed (1 change)

- [mysql-image-tag-to-8.4.3 (#204)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3f4e5e8)
 
 
 


### Security (1 change)

- [CVE-2026-33186-data-streamer (#199)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2e9338b)
 
 
 
 

 


<a name="v3.40.0"></a>
## [v3.40.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.39.2...v3.40.0) - 2026-04-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.81.0-release.b0bda04634    |
| backend       | 1.81.0-release.b0bda04634    |
| crons         | 1.81.0-release.b0bda04634    |
| data_streamer | 4.84.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.81.0-release.b0bda04634    |
| keycloak      | 1.81.0-release.b0bda04634    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |




 
 


### Security (2 changes)

- [CVE-2026-33186-data-streamer (#200)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d4c6bf3)
 

- [cves-22184-and-27171-fix (#191)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/62e0495)
 
 
 


### Added (1 change)

- [validation-chart-changes-in-main-with-latest-rc-app-version (#198)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/01eecc6)
 
 
 


### Changed (1 change)

- [bump-data-streamer-to-4-83-0 (#196)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f1adf7d)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.39.2"></a>
## [v3.39.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.39.1...v3.39.2) - 2026-03-31



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.80.1-release.706194ee77    |
| backend       | 1.80.1-release.706194ee77    |
| crons         | 1.80.1-release.706194ee77    |
| data_streamer | 4.84.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.80.1-release.706194ee77    |
| keycloak      | 1.80.1-release.706194ee77    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 


### Security (1 change)

- [CVE-2026-33186-data-streamer (#202)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ad6af2f)
 
 
 
 

 


<a name="v3.39.1"></a>
## [v3.39.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.39.0...v3.39.1) - 2026-03-15



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.80.1-release.706194ee77    |
| backend       | 1.80.1-release.706194ee77    |
| crons         | 1.80.1-release.706194ee77    |
| data_streamer | 4.81.0-alpine-3.23.0-r3.lr-0 |
| frontend      | 1.80.1-release.706194ee77    |
| keycloak      | 1.80.1-release.706194ee77    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 
 

 


<a name="v3.39.0"></a>
## [v3.39.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.38.2...v3.39.0) - 2026-03-11



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.80.0-release.e66fa73c1a    |
| backend       | 1.80.0-release.e66fa73c1a    |
| crons         | 1.80.0-release.e66fa73c1a    |
| data_streamer | 4.81.0-alpine-3.23.0-r3.lr-0 |
| frontend      | 1.80.0-release.e66fa73c1a    |
| keycloak      | 1.80.0-release.e66fa73c1a    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |






 
 


### Security (2 changes)

- [cves-22184-and-27171-fix (#193)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/23c204e)
 

- [bump-datastreamer-to-4-81-0-alpine-3-23-0-r-2-lr-0 (#186)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/221fab6)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Changed (1 change)

- [mysql-flags (#188)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/eecc62b)


  Co-authored-by: yonik-lr <yonik@lightrun.com>
 
 
 


### Added (1 change)

- [documentation-for-mandatory-keycloak-secret-for-external-secrets-usecase (#189)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d773e3b)
 
 
 
 

 


<a name="v3.38.2"></a>
## [v3.38.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.38.1...v3.38.2) - 2026-03-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.79.0-release.2ace7a8e84    |
| backend       | 1.79.0-release.2ace7a8e84    |
| crons         | 1.79.0-release.2ace7a8e84    |
| data_streamer | 4.73.0-alpine-3.23.0-r2.lr-0 |
| frontend      | 1.79.0-release.2ace7a8e84    |
| keycloak      | 1.79.0-release.2ace7a8e84    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-1            |
| redis         | 7.2.10-alpine-3.23.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r2.lr-0 |
 
 


### Changed (1 change)

- [mysql-flags (#188) (#190)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b8e1758)


  Co-authored-by: Gal Mor <galm@lightrun.com>
 
 
 
 

 


<a name="v3.38.1"></a>
## [v3.38.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.38.0...v3.38.1) - 2026-03-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.79.0-release.2ace7a8e84    |
| backend       | 1.79.0-release.2ace7a8e84    |
| crons         | 1.79.0-release.2ace7a8e84    |
| data_streamer | 4.73.0-alpine-3.23.0-r2.lr-0 |
| frontend      | 1.79.0-release.2ace7a8e84    |
| keycloak      | 1.79.0-release.2ace7a8e84    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-1            |
| redis         | 7.2.10-alpine-3.23.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r2.lr-0 |
 
 
 

 


<a name="v3.38.0"></a>
## [v3.38.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.7...v3.38.0) - 2026-02-24



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.79.0-release.2ace7a8e84    |
| backend       | 1.79.0-release.2ace7a8e84    |
| crons         | 1.79.0-release.2ace7a8e84    |
| data_streamer | 4.73.0-alpine-3.23.0-r2.lr-0 |
| frontend      | 1.79.0-release.2ace7a8e84    |
| keycloak      | 1.79.0-release.2ace7a8e84    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-1            |
| redis         | 7.2.10-alpine-3.23.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r2.lr-0 |


 
 


### Security (1 change)

- [cve-2025-15467-rabbitmq (#183)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2eae0fa)
 
 
 


### Added (1 change)

- [mcp-authentication-path-rewrite-for-amazon-q (#182)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/71f0416)
 
 
 
 

 


<a name="v3.37.7"></a>
## [v3.37.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.6...v3.37.7) - 2026-05-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.5-release.392a10424a    |
| backend       | 1.78.5-release.392a10424a    |
| crons         | 1.78.5-release.392a10424a    |
| data_streamer | 4.88.0-alpine-3.23.0-r4.lr-0 |
| frontend      | 1.78.5-release.392a10424a    |
| keycloak      | 1.78.5-release.392a10424a    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |
 
 


### Changed (1 change)

- [bump-data-streamer-to-4-88 (#212)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1c79844)
 
 
 
 

 


<a name="v3.37.6"></a>
## [v3.37.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.5...v3.37.6) - 2026-04-16



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.4-release.694920015c    |
| backend       | 1.78.4-release.694920015c    |
| crons         | 1.78.4-release.694920015c    |
| data_streamer | 4.84.0-alpine-3.23.0-r4.lr-0 |
| frontend      | 1.78.4-release.694920015c    |
| keycloak      | 1.78.4-release.694920015c    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r4.lr-0 |
| router        | 1.28.3-alpine-3.23.0-r4.lr-0 |
 
 


### Changed (1 change)

- [alpine-r4-lightrun-services (#209)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/621aab6)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.37.5"></a>
## [v3.37.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.4...v3.37.5) - 2026-04-12



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.3-release.7549694948    |
| backend       | 1.78.3-release.7549694948    |
| crons         | 1.78.3-release.7549694948    |
| data_streamer | 4.84.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.78.3-release.7549694948    |
| keycloak      | 1.78.3-release.7549694948    |
| mysql         | 8.4.3                        |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 
 

 


<a name="v3.37.4"></a>
## [v3.37.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.3...v3.37.4) - 2026-03-31



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.3-release.7549694948    |
| backend       | 1.78.3-release.7549694948    |
| crons         | 1.78.3-release.7549694948    |
| data_streamer | 4.84.0-alpine-3.23.0-r0.lr-0 |
| frontend      | 1.78.3-release.7549694948    |
| keycloak      | 1.78.3-release.7549694948    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 


### Security (1 change)

- [CVE-2026-33186-data-streamer (#201)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/faabc8d)
 
 
 
 

 


<a name="v3.37.3"></a>
## [v3.37.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.2...v3.37.3) - 2026-03-30



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.3-release.7549694948    |
| backend       | 1.78.3-release.7549694948    |
| crons         | 1.78.3-release.7549694948    |
| data_streamer | 4.83.0-alpine-3.23.0-r3.lr-0 |
| frontend      | 1.78.3-release.7549694948    |
| keycloak      | 1.78.3-release.7549694948    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 


### Changed (1 change)

- [bump-data-streamer-to-4-83-0 (#196) (#197)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bc7ca3e)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.37.2"></a>
## [v3.37.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.1...v3.37.2) - 2026-03-11



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.2-release.fe2a3d8d24    |
| backend       | 1.78.2-release.fe2a3d8d24    |
| crons         | 1.78.2-release.fe2a3d8d24    |
| data_streamer | 4.81.0-alpine-3.23.0-r3.lr-0 |
| frontend      | 1.78.2-release.fe2a3d8d24    |
| keycloak      | 1.78.2-release.fe2a3d8d24    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 
 

 


<a name="v3.37.1"></a>
## [v3.37.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.37.0...v3.37.1) - 2026-03-10



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.1-release.50c00dd094    |
| backend       | 1.78.1-release.50c00dd094    |
| crons         | 1.78.1-release.50c00dd094    |
| data_streamer | 4.81.0-alpine-3.23.0-r3.lr-0 |
| frontend      | 1.78.1-release.50c00dd094    |
| keycloak      | 1.78.1-release.50c00dd094    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-2            |
| redis         | 7.2.10-alpine-3.23.0-r3.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r3.lr-0 |
 
 


### Security (2 changes)

- [cves-fix-to-qsr (#192)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9c902a2)
 

- [bump-datastreamer-to-4-81-0-alpine-3-23-0-r-2-lr-0 (#187)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c8ed68d)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.37.0"></a>
## [v3.37.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.36.0...v3.37.0) - 2026-02-22



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.78.0-release.740474a489    |
| backend       | 1.78.0-release.740474a489    |
| crons         | 1.78.0-release.740474a489    |
| data_streamer | 4.73.0-alpine-3.23.0-r2.lr-0 |
| frontend      | 1.78.0-release.740474a489    |
| keycloak      | 1.78.0-release.740474a489    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-1            |
| redis         | 7.2.10-alpine-3.23.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r2.lr-0 |


 
 


### Security (3 changes)

- [178-fix-cve-2025-15467 (#185)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9f94b0e)
 

- [CVE-2025-15467-images-defaults (#178)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7872043)
 

- [update-image-versions (#175)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6acf2e7)
 
 
 


### Added (1 change)

- [keycloak-authorization-server-metadata-endpoint-proxy (#181)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/037b124)
 
 
 
 

 


<a name="v3.36.0"></a>
## [v3.36.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.35.0...v3.36.0) - 2026-01-27



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.77.0-release.b059f02cd1    |
| backend       | 1.77.0-release.b059f02cd1    |
| crons         | 1.77.0-release.b059f02cd1    |
| data_streamer | 4.73.0-alpine-3.23.0-r1.lr-0 |
| frontend      | 1.77.0-release.b059f02cd1    |
| keycloak      | 1.77.0-release.b059f02cd1    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.23.0-r1.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r1.lr-0 |


 
 


### Security (1 change)

- [cherry-pick-alpine-336 (#177)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/827a0e0)
 
 
 


### Fixed (1 change)

- [chart-to-fit-new-KC-version (#171)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/45b3303)


  Co-authored-by: yonik-lr <yonik@lightrun.com>
 
 
 


### Added (1 change)

- [support-for-higher-timout-for-lightrun-mcp-for-onprem-documentation (#172)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/aaddcde)
 
 
 
 

 


<a name="v3.35.0"></a>
## [v3.35.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.34.0...v3.35.0) - 2026-01-13



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.76.0-release.fe5eaad5af    |
| backend       | 1.76.0-release.fe5eaad5af    |
| crons         | 1.76.0-release.fe5eaad5af    |
| data_streamer | 4.73.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.76.0-release.fe5eaad5af    |
| keycloak      | 1.76.0-release.fe5eaad5af    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |


 
 


### Changed (1 change)

- [client-max-body-size-to-50m-to-support-artifacts-upgrade-without-version-upgrade (#168)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/db20f49)
 
 
 


### Added (1 change)

- [support-for-higher-timout-for-lightrun-mcp (#165)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c88dc02)


  Co-authored-by: erezke <erezk@lightrun.com>
 
 
 


### Removed (2 changes)

- [workaround-for-kc-after-its-upgrade-revert (#166)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2492944)
 

- [workaround-for-kc-after-its-upgrade (#155)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/42d7bac)
 
 
 
 

 


<a name="v3.34.0"></a>
## [v3.34.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.33.0...v3.34.0) - 2026-01-04



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.75.0-release.d75d889a4c    |
| backend       | 1.75.0-release.d75d889a4c    |
| crons         | 1.75.0-release.d75d889a4c    |
| data_streamer | 4.73.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.75.0-release.d75d889a4c    |
| keycloak      | 1.75.0-release.d75d889a4c    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |


 
 


### Changed (1 change)

- [client-max-body-size-to-50m-to-support-artifacts-upgrade-without-version-upgrade (#169)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2c9ba88)
 
 
 


### Removed (1 change)

- [pvc-from-rabbitmq (#162)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a64e103)
 
 
 


### Security (1 change)

- [update-data-streamer-tag-fix-cve (#163)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d4ac678)
 
 
 
 

 


<a name="v3.33.0"></a>
## [v3.33.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.32.1...v3.33.0) - 2025-12-21



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.74.0-release.9e9887f587    |
| backend       | 1.74.0-release.9e9887f587    |
| crons         | 1.74.0-release.9e9887f587    |
| data_streamer | 4.71.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.74.0-release.9e9887f587    |
| keycloak      | 1.74.0-release.9e9887f587    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |




 
 
 

 


<a name="v3.32.1"></a>
## [v3.32.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.32.0...v3.32.1) - 2025-12-09



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.73.1-release.61900223ff    |
| backend       | 1.73.1-release.61900223ff    |
| crons         | 1.73.1-release.61900223ff    |
| data_streamer | 4.71.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.73.1-release.61900223ff    |
| keycloak      | 1.73.1-release.61900223ff    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.32.0"></a>
## [v3.32.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.31.0...v3.32.0) - 2025-12-02



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.73.0-release.266933c051    |
| backend       | 1.73.0-release.266933c051    |
| crons         | 1.73.0-release.266933c051    |
| data_streamer | 4.71.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.73.0-release.266933c051    |
| keycloak      | 1.73.0-release.266933c051    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |


 
 


### Fixed (1 change)

- [data-streamer-cve-2025-58187 (#161)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6971447)
 
 
 
 

 


<a name="v3.31.0"></a>
## [v3.31.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.9...v3.31.0) - 2025-11-18



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.72.0-release.323d6e609d    |
| backend       | 1.72.0-release.323d6e609d    |
| crons         | 1.72.0-release.323d6e609d    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.72.0-release.323d6e609d    |
| keycloak      | 1.72.0-release.323d6e609d    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |




 
 


### Fixed (1 change)

- [validation-to-use-license-v2-for-3-30-0-charts-and-license-v1-for-below-versions (#158)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c8b7768)
 
 
 


### Changed (1 change)

- [cleanup (#154)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/192e800)
 
 
 
 

 


<a name="v3.30.9"></a>
## [v3.30.9](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.8...v3.30.9) - 2026-02-01



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.9-release.3f5a9dd8a4    |
| backend       | 1.71.9-release.3f5a9dd8a4    |
| crons         | 1.71.9-release.3f5a9dd8a4    |
| data_streamer | 4.73.0-alpine-3.23.0-r2.lr-0 |
| frontend      | 1.71.9-release.3f5a9dd8a4    |
| keycloak      | 1.71.9-release.3f5a9dd8a4    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.23.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r2.lr-0 |
 
 


### Security (1 change)

- [cve-2025-15467 (#179)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c9667f7)
 
 
 
 

 


<a name="v3.30.8"></a>
## [v3.30.8](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.7...v3.30.8) - 2026-01-26



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.8-release.310642465d    |
| backend       | 1.71.8-release.310642465d    |
| crons         | 1.71.8-release.310642465d    |
| data_streamer | 4.73.0-alpine-3.23.0-r1.lr-0 |
| frontend      | 1.71.8-release.310642465d    |
| keycloak      | 1.71.8-release.310642465d    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.23.0-r1.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r1.lr-0 |
 
 
 

 


<a name="v3.30.7"></a>
## [v3.30.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.6...v3.30.7) - 2026-01-25



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.7-release.b8a11c3689    |
| backend       | 1.71.7-release.b8a11c3689    |
| crons         | 1.71.7-release.b8a11c3689    |
| data_streamer | 4.73.0-alpine-3.23.0-r1.lr-0 |
| frontend      | 1.71.7-release.b8a11c3689    |
| keycloak      | 1.71.7-release.b8a11c3689    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.23.0-r1.lr-0 |
| router        | 1.28.0-alpine-3.23.0-r1.lr-0 |
 
 


### Security (1 change)

- [cherry-pick-alpine (#176)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/27a9bd9)
 
 
 


### Fixed (1 change)

- [chart-to-fit-new-KC-version-cherry-pick (#174)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/07b4936)


  Co-authored-by: Gal Mor <galm@lightrun.com>
 
 
 
 

 


<a name="v3.30.6"></a>
## [v3.30.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.5...v3.30.6) - 2026-01-23



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.6-release.31813e0cb5    |
| backend       | 1.71.6-release.31813e0cb5    |
| crons         | 1.71.6-release.31813e0cb5    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.6-release.31813e0cb5    |
| keycloak      | 1.71.6-release.31813e0cb5    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.30.5"></a>
## [v3.30.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.4...v3.30.5) - 2025-12-30



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.5-release.47928d5d12    |
| backend       | 1.71.5-release.47928d5d12    |
| crons         | 1.71.5-release.47928d5d12    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.5-release.47928d5d12    |
| keycloak      | 1.71.5-release.47928d5d12    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.30.4"></a>
## [v3.30.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.3...v3.30.4) - 2025-12-21



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.4-release.e0272776a4    |
| backend       | 1.71.4-release.e0272776a4    |
| crons         | 1.71.4-release.e0272776a4    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.4-release.e0272776a4    |
| keycloak      | 1.71.4-release.e0272776a4    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.30.3"></a>
## [v3.30.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.2...v3.30.3) - 2025-11-30



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.3-release.a447b644a6    |
| backend       | 1.71.3-release.a447b644a6    |
| crons         | 1.71.3-release.a447b644a6    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.3-release.a447b644a6    |
| keycloak      | 1.71.3-release.a447b644a6    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.30.2"></a>
## [v3.30.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.1...v3.30.2) - 2025-11-19



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.2-release.6a2d679e34    |
| backend       | 1.71.2-release.6a2d679e34    |
| crons         | 1.71.2-release.6a2d679e34    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.2-release.6a2d679e34    |
| keycloak      | 1.71.2-release.6a2d679e34    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.30.1"></a>
## [v3.30.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.30.0...v3.30.1) - 2025-11-09



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.1-release.476d14b323    |
| backend       | 1.71.1-release.476d14b323    |
| crons         | 1.71.1-release.476d14b323    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.1-release.476d14b323    |
| keycloak      | 1.71.1-release.476d14b323    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 


### Changed (1 change)

- [rabbitmq-enable-by-default (#156)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/79398b4)
 
 
 
 

 


<a name="v3.30.0"></a>
## [v3.30.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.29.1...v3.30.0) - 2025-11-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.71.0-release.db9706006f    |
| backend       | 1.71.0-release.db9706006f    |
| crons         | 1.71.0-release.db9706006f    |
| data_streamer | 4.68.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.71.0-release.db9706006f    |
| keycloak      | 1.71.0-release.db9706006f    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |




 
 


### Changed (1 change)

- [bump-data-streamer-to-4-68-0-alpine-3-22-0-r-2-lr-0 (#151)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b521a42)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (1 change)

- [chart-release-automation (#147)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d43a2f7)
 
 
 
 

 


<a name="v3.29.1"></a>
## [v3.29.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.29.0...v3.29.1) - 2025-10-26



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.70.3-release.d6518412eb    |
| backend       | 1.70.3-release.d6518412eb    |
| crons         | 1.70.3-release.d6518412eb    |
| data_streamer | 4.63.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.70.3-release.d6518412eb    |
| keycloak      | 1.70.3-release.d6518412eb    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.29.0"></a>
## [v3.29.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.28.1...v3.29.0) - 2025-10-22



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.70.2-release.8c297ca52b    |
| backend       | 1.70.2-release.8c297ca52b    |
| crons         | 1.70.2-release.8c297ca52b    |
| data_streamer | 4.63.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.70.2-release.8c297ca52b    |
| keycloak      | 1.70.2-release.8c297ca52b    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |




 
 


### Security (1 change)

- [update-image-tags-to-fix-cves (#148)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3269737)
 
 
 


### Fixed (1 change)

- [readOnlyRootFilesystem-issue-for-artifacts-and-keycloak (#143)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/540cade)
 
 
 


### Removed (1 change)

- [deprecated-settings-from-jcache-config (#144)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/123b586)
 
 
 
 

 


<a name="v3.28.1"></a>
## [v3.28.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.28.0...v3.28.1) - 2025-10-12



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.69.1-release.058ee2f376    |
| backend       | 1.69.1-release.058ee2f376    |
| crons         | 1.69.1-release.058ee2f376    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.69.1-release.058ee2f376    |
| keycloak      | 1.69.1-release.058ee2f376    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 


### Fixed (1 change)

- [readOnlyRootFilesystem-issue-for-artifacts-and-keycloak-cherry-pick-for-3.28 (#146)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/da16b97)
 
 
 
 

 


<a name="v3.28.0"></a>
## [v3.28.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.27.1...v3.28.0) - 2025-10-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.69.0-release.053cf2a695    |
| backend       | 1.69.0-release.053cf2a695    |
| crons         | 1.69.0-release.053cf2a695    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.69.0-release.053cf2a695    |
| keycloak      | 1.69.0-release.053cf2a695    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |




 
 


### Added (1 change)

- [support-custom-ca (#138)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bd8ea31)
 
 
 


### Changed (1 change)

- [enable-crons-service-by-default (#140)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f8c5cdf)


  Co-authored-by: Moshiko <moshikos@lightrun.com>
 
 
 


### Fixed (1 change)

- [broken-anchors-in-docs (#139)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2ec4597)
 
 
 
 

 


<a name="v3.27.1"></a>
## [v3.27.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.27.0...v3.27.1) - 2025-09-28



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.68.1-release.2b5ede413c    |
| backend       | 1.68.1-release.2b5ede413c    |
| crons         | 1.68.1-release.2b5ede413c    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.68.1-release.2b5ede413c    |
| keycloak      | 1.68.1-release.2b5ede413c    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 


### Changed (1 change)

- [enable-crons-service-by-default (cherry pick 3.27) (#142)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ee43d83)


  Co-authored-by: Moshiko <moshikos@lightrun.com>
 
 
 
 

 


<a name="v3.27.0"></a>
## [v3.27.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.26.1...v3.27.0) - 2025-09-21



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.68.0-release.cb254a7ef1    |
| backend       | 1.68.0-release.cb254a7ef1    |
| crons         | 1.68.0-release.cb254a7ef1    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.68.0-release.cb254a7ef1    |
| keycloak      | 1.68.0-release.cb254a7ef1    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |






 
 


### Fixed (1 change)

- [`router`-and-`chart-helper`-tags-to-resolve-CVE (#136)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/73789ff)
 
 
 


### Changed (1 change)

- [keyclock-cache-stack (#133)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/03081d6)
 
 
 
 

 


<a name="v3.26.1"></a>
## [v3.26.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.26.0...v3.26.1) - 2025-09-14



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.67.1-release.69bcdd888d    |
| backend       | 1.67.1-release.69bcdd888d    |
| crons         | 1.67.1-release.69bcdd888d    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.67.1-release.69bcdd888d    |
| keycloak      | 1.67.1-release.69bcdd888d    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.26.0"></a>
## [v3.26.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.25.2...v3.26.0) - 2025-09-10



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.67.0-release.f1c147d620    |
| backend       | 1.67.0-release.f1c147d620    |
| crons         | 1.67.0-release.f1c147d620    |
| data_streamer | 4.63.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.67.0-release.f1c147d620    |
| keycloak      | 1.67.0-release.f1c147d620    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |




 
 


### Changed (1 change)

- [keyclock-cache-stack-cp (#134)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1074aad)
 
 
 


### Fixed (3 changes)

- [broken-link (#132)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/747048d)
 

- [http-scheme (#130)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e44d77c)
 

- [make-async-profiler-init-container-failures-non-blocking (#126)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2fa1cb1)
 
 
 


### Security (1 change)

- [upgraded-data-streamer-to-4.63.0 (#131)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/cc0d8ba)
 
 
 
 

 


<a name="v3.25.2"></a>
## [v3.25.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.25.1...v3.25.2) - 2025-09-09



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.66.2-release.dfa961cafb    |
| backend       | 1.66.2-release.dfa961cafb    |
| crons         | 1.66.2-release.dfa961cafb    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.66.2-release.dfa961cafb    |
| keycloak      | 1.66.2-release.dfa961cafb    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.25.1"></a>
## [v3.25.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.25.0...v3.25.1) - 2025-08-31



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.66.1-release.d4dc525f84    |
| backend       | 1.66.1-release.d4dc525f84    |
| crons         | 1.66.1-release.d4dc525f84    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.66.1-release.d4dc525f84    |
| keycloak      | 1.66.1-release.d4dc525f84    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.25.0"></a>
## [v3.25.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.24.1...v3.25.0) - 2025-08-24



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.66.0-release.4f92d4c5d0    |
| backend       | 1.66.0-release.4f92d4c5d0    |
| crons         | 1.66.0-release.4f92d4c5d0    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.66.0-release.4f92d4c5d0    |
| keycloak      | 1.66.0-release.4f92d4c5d0    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |






 
 


### Removed (1 change)

- [tests-from-templates-due-to-helm-ignore-behaivor-during-ci-when-used-during-helm-test (#127)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e6f6411)
 
 
 


### Added (2 changes)

- [helm-ignore-for-tests-folder-when-packaging-chart (#125)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/403c49c)
 

- [documentation-for-external-rabbitmq-configuration-and-updated-local-rabbitme-docs (#121)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bdb39c6)
 
 
 


### Fixed (2 changes)

- [data-streamer-cve-by-bumping-version-to-4.61.0-reverted (#124)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b2b3355)
 

- [data-streamer-cve-by-bumping-version-to-4.61.0 (#123)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/54ba49e)
 
 
 
 

 


<a name="v3.24.1"></a>
## [v3.24.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.24.0...v3.24.1) - 2025-08-17



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.65.1-release.3b872fa607    |
| backend       | 1.65.1-release.3b872fa607    |
| crons         | 1.65.1-release.3b872fa607    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.65.1-release.3b872fa607    |
| keycloak      | 1.65.1-release.3b872fa607    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.24.0"></a>
## [v3.24.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.13...v3.24.0) - 2025-08-11



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.65.0-release.dbbc13e864    |
| backend       | 1.65.0-release.dbbc13e864    |
| crons         | 1.65.0-release.dbbc13e864    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.65.0-release.dbbc13e864    |
| keycloak      | 1.65.0-release.dbbc13e864    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |




 
 


### Changed (2 changes)

- [deprecated-keycloak-env-vars (#122)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/8edcc07)
 

- [bump redis to 7.2.10 (#116)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ba17dab)
 
 
 
 

 


<a name="v3.23.13"></a>
## [v3.23.13](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.12...v3.23.13) - 2025-10-28



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.10-release.6620baba6a   |
| backend       | 1.64.10-release.6620baba6a   |
| crons         | 1.64.10-release.6620baba6a   |
| data_streamer | 4.63.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.64.10-release.6620baba6a   |
| keycloak      | 1.64.10-release.6620baba6a   |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 
 

 


<a name="v3.23.12"></a>
## [v3.23.12](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.11...v3.23.12) - 2025-10-27



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.9-release.1391364a72    |
| backend       | 1.64.9-release.1391364a72    |
| crons         | 1.64.9-release.1391364a72    |
| data_streamer | 4.63.0-alpine-3.22.0-r2.lr-0 |
| frontend      | 1.64.9-release.1391364a72    |
| keycloak      | 1.64.9-release.1391364a72    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine.lr-0            |
| redis         | 7.2.10-alpine-3.22.0-r2.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r2.lr-0 |
 
 


### Security (1 change)

- [update-image-tags-to-fix-cves (#148) (#149)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5b19960)
 
 
 
 

 


<a name="v3.23.11"></a>
## [v3.23.11](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.10...v3.23.11) - 2025-10-07



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.8-release.5dc3cc5743    |
| backend       | 1.64.8-release.5dc3cc5743    |
| crons         | 1.64.8-release.5dc3cc5743    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.8-release.5dc3cc5743    |
| keycloak      | 1.64.8-release.5dc3cc5743    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 
 

 


<a name="v3.23.10"></a>
## [v3.23.10](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.9...v3.23.10) - 2025-10-06



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.7-release.de32b65dd6    |
| backend       | 1.64.7-release.de32b65dd6    |
| crons         | 1.64.7-release.de32b65dd6    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.7-release.de32b65dd6    |
| keycloak      | 1.64.7-release.de32b65dd6    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 


### Fixed (1 change)

- [readOnlyRootFilesystem-issue-for-artifacts-and-keycloak-cherry-pick-for-sap (#145)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d159172)
 
 
 
 

 


<a name="v3.23.9"></a>
## [v3.23.9](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.8...v3.23.9) - 2025-10-05



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.7-release.de32b65dd6    |
| backend       | 1.64.7-release.de32b65dd6    |
| crons         | 1.64.7-release.de32b65dd6    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.7-release.de32b65dd6    |
| keycloak      | 1.64.7-release.de32b65dd6    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 
 

 


<a name="v3.23.8"></a>
## [v3.23.8](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.7...v3.23.8) - 2025-09-17



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.6-release.d47d361a70    |
| backend       | 1.64.6-release.d47d361a70    |
| crons         | 1.64.6-release.d47d361a70    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.6-release.d47d361a70    |
| keycloak      | 1.64.6-release.d47d361a70    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-1 |
 
 


### Fixed (1 change)

- [`router`-and-`chart-helper`-tags-to-resolve-CVE (#136) (#137)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/53d29f5)
 
 
 
 

 


<a name="v3.23.7"></a>
## [v3.23.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.6...v3.23.7) - 2025-09-11



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.5-release.60958a9009    |
| backend       | 1.64.5-release.60958a9009    |
| crons         | 1.64.5-release.60958a9009    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.5-release.60958a9009    |
| keycloak      | 1.64.5-release.60958a9009    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.6"></a>
## [v3.23.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.5...v3.23.6) - 2025-08-26



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.4-release.4d96a911d1    |
| backend       | 1.64.4-release.4d96a911d1    |
| crons         | 1.64.4-release.4d96a911d1    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.4-release.4d96a911d1    |
| keycloak      | 1.64.4-release.4d96a911d1    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 


### Removed (1 change)

- [tests-from-templates-due-to-helm-ignore-behaivor-… (#128)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1c3b181)
 
 
 


### Changed (1 change)

- [deprecated-keycloak-env-vars (#122) (#129)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/17cf438)
 
 
 
 

 


<a name="v3.23.5"></a>
## [v3.23.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.4...v3.23.5) - 2025-08-25



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.4-release.4d96a911d1    |
| backend       | 1.64.4-release.4d96a911d1    |
| crons         | 1.64.4-release.4d96a911d1    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.4-release.4d96a911d1    |
| keycloak      | 1.64.4-release.4d96a911d1    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.4"></a>
## [v3.23.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.3...v3.23.4) - 2025-08-20



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.4-release.4d96a911d1    |
| backend       | 1.64.4-release.4d96a911d1    |
| crons         | 1.64.4-release.4d96a911d1    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.4-release.4d96a911d1    |
| keycloak      | 1.64.4-release.4d96a911d1    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.3"></a>
## [v3.23.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.2...v3.23.3) - 2025-08-12



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.3-release.64b0fee50a    |
| backend       | 1.64.3-release.64b0fee50a    |
| crons         | 1.64.3-release.64b0fee50a    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.3-release.64b0fee50a    |
| keycloak      | 1.64.3-release.64b0fee50a    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.2"></a>
## [v3.23.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.1...v3.23.2) - 2025-08-07



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.2-release.7b094fb087    |
| backend       | 1.64.2-release.7b094fb087    |
| crons         | 1.64.2-release.7b094fb087    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.2-release.7b094fb087    |
| keycloak      | 1.64.2-release.7b094fb087    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.1"></a>
## [v3.23.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.23.0...v3.23.1) - 2025-08-03



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.1-release.a32f94ba1e    |
| backend       | 1.64.1-release.a32f94ba1e    |
| crons         | 1.64.1-release.a32f94ba1e    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.1-release.a32f94ba1e    |
| keycloak      | 1.64.1-release.a32f94ba1e    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-1 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.23.0"></a>
## [v3.23.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.22.1...v3.23.0) - 2025-07-30



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.64.0-release.b8a5de8681    |
| backend       | 1.64.0-release.b8a5de8681    |
| crons         | 1.64.0-release.b8a5de8681    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.64.0-release.b8a5de8681    |
| keycloak      | 1.64.0-release.b8a5de8681    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.10-alpine-3.22.0-r0.lr-0 |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |




 
 


### Changed (2 changes)

- [bump redis to 7.2.10 (#116) (#117)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f6f2a68)
 

- [cron-service-resources (#112)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5a82985)
 
 
 


### Added (1 change)

- [ratio-capability-when-calculating-heap-size-for-services (#115)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d849114)
 
 
 
 

 


<a name="v3.22.1"></a>
## [v3.22.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.22.0...v3.22.1) - 2025-07-20



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.63.1-release.45eff1e031    |
| backend       | 1.63.1-release.45eff1e031    |
| crons         | 1.63.1-release.45eff1e031    |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.63.1-release.45eff1e031    |
| keycloak      | 1.63.1-release.45eff1e031    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.9-alpine-3.22.0-r0.lr-0  |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |
 
 
 

 


<a name="v3.22.0"></a>
## [v3.22.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.21.1...v3.22.0) - 2025-07-20



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.63.1-release.45eff1e031    |
| backend       | 1.63.1-release.45eff1e031    |
| crons         |                              |
| data_streamer | 4.56.0-alpine-3.22.0-r0.lr-0 |
| frontend      | 1.63.1-release.45eff1e031    |
| keycloak      | 1.63.1-release.45eff1e031    |
| mysql         | 8.0.38                       |
| rabbitmq      | 4.0.9-alpine-3.22.0-r0.lr-0  |
| redis         | 7.2.9-alpine-3.22.0-r0.lr-0  |
| router        | 1.28.0-alpine-3.22.0-r0.lr-0 |




 
 


### Changed (1 change)

- [cron-service-resources (#112) (#113)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/74c1c64)
 
 
 


### Documentation (1 change)

- [max connections instructions in database.md to account for cron service (#107)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3bceeba)
 
 
 


### Fixed (2 changes)

- [cron-helper (#111)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1047bd3)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 

- [rabbitmq-naming-convention (#109)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3271181)
 
 
 


### Added (1 change)

- [new-crons-service (#106)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/12f79d6)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Security (2 changes)

- [fixing-alpine-cves-in-chart-helper-and-data-streamer (#110)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/555f31f)
 

- [fixing-alpine-cves-in-common-base-image (#108)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6fc0bab)
 
 
 
 

 


<a name="v3.21.1"></a>
## [v3.21.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.21.0...v3.21.1) - 2025-07-06



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.62.1-release.98c1867bba    |
| backend       | 1.62.1-release.98c1867bba    |
| data_streamer | 4.56.0-alpine-3.21.3-r0.lr-0 |
| frontend      | 1.62.1-release.98c1867bba    |
| keycloak      | 1.62.1-release.98c1867bba    |
| mysql         | 8.0.38                       |
| rabbitmq      | 3.12.14-alpine               |
| redis         | 7.2.9-alpine-3.21.3-r0.lr-0  |
| router        | 1.26.3-alpine-3.21.3-r0.lr-0 |
 
 
 

 


<a name="v3.21.0"></a>
## [v3.21.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.20.0...v3.21.0) - 2025-06-30



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.62.0-release.3e937ac76a    |
| backend       | 1.62.0-release.3e937ac76a    |
| data_streamer | 4.56.0-alpine-3.21.3-r0.lr-0 |
| frontend      | 1.62.0-release.3e937ac76a    |
| keycloak      | 1.62.0-release.3e937ac76a    |
| mysql         | 8.0.38                       |
| rabbitmq      | 3.12.14-alpine               |
| redis         | 7.2.9-alpine-3.21.3-r0.lr-0  |
| router        | 1.26.3-alpine-3.21.3-r0.lr-0 |


 
 


### Removed (1 change)

- [the-option-to-configure-general-system-config-file-path (#92)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/04f938d)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (3 changes)

- [salesforce-environment-variables-for-backend (#93)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ddc29c8)
 

- [artifacts-service-to-lightrun-helm-chart-docs](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2d28a04)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 

- [acl-for-router-status-endpoint (#91)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2312ae2)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.20.0"></a>
## [v3.20.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.19.0...v3.20.0) - 2025-06-22



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.61.0-release.de34f38011    |
| backend       | 1.61.0-release.de34f38011    |
| data_streamer | 4.56.0-alpine-3.21.3-r0.lr-0 |
| frontend      | 1.61.0-release.de34f38011    |
| keycloak      | 1.61.0-release.de34f38011    |
| mysql         | 8.0.38                       |
| rabbitmq      | 3.12.14-alpine               |
| redis         | 7.2.9-alpine-3.21.3-r0.lr-0  |
| router        | 1.26.3-alpine-3.21.3-r0.lr-0 |


 
 


### Changed (2 changes)

- [data-streamer-version-to-4.56.0-alpine-3.21.3-r0.lr-0 (#88)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/fa48e4b)
 

- [upgrade redis to 7.2.9-r0 (#86)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/309d93f)
 
 
 


### Added (1 change)

- [monitoring-and-alerting-guide (#61)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/861addd)
 
 
 
 

 


<a name="v3.19.0"></a>
## [v3.19.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.18.0...v3.19.0) - 2025-06-09



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.60.0-release.209dd9d600    |
| backend       | 1.60.0-release.209dd9d600    |
| data_streamer | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend      | 1.60.0-release.209dd9d600    |
| keycloak      | 1.60.0-release.209dd9d600    |
| mysql         | 8.0.38                       |
| rabbitmq      | 3.12.14-alpine               |
| redis         | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router        | 1.26.3-alpine-3.21.3-r0.lr-0 |


 
 


### Changed (4 changes)

- [keycloak-switch-to-statefulset (#80)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9d80955)
 

- [bump-redis-to-7.2.8-alpine-3.21.3-r0.lr-0 (#77)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4808155)
 

- [encryption-key-logic-to-be-optional-in-all-cases (#65)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5d1d456)
 

- [encryption-key-logic-to-not-fail-when-key-does-not-exist (#64)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/719cf2a)
 
 
 


### Fixed (2 changes)

- [cves-in-data-streamer-by-bumping-version-to-4.55.0 (#74)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/eb781e6)
 

- [not-create-system-configuration-if-content-and-signature-empty (#71)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/db1bcc7)
 
 
 


### Added (2 changes)

- [system-config (#69)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/47cc7d1)


  Add System Configuration feature
  
  Introduce system configuration support for advanced Lightrun server settings.
  The feature allows providing a signed JSON config file through ConfigMap.
  Documentation available at docs/advanced/system_config.md
 

- [openai-admin-api-key-support (#67)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f9a9b85)
 
 
 
 

 


<a name="v3.18.0"></a>
## [v3.18.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.17.0...v3.18.0) - 2025-05-27



### Versions

| Image         | Tag                          |
|---------------|------------------------------|
| artifacts     | 1.59.0-release.50ad36cad6    |
| backend       | 1.59.0-release.50ad36cad6    |
| data_streamer | 4.54.1-alpine-3.21.3-r0.lr-0 |
| frontend      | 1.59.0-release.50ad36cad6    |
| keycloak      | 1.59.0-release.50ad36cad6    |
| mysql         | 8.0.38                       |
| rabbitmq      | 3.12.14-alpine               |
| redis         | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router        | 1.26.3-alpine-3.21.3-r0.lr-0 |






 
 


### Changed (2 changes)

- [bump-redis-to-7.2.8-alpine-3.21.3-r0.lr-0 (#77) (#79)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c8c3d80)
 

- [encryption-key-logic-to-be-optional-in-all-cases … (#66)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/baa25c2)
 
 
 


### Fixed (1 change)

- [not-create-system-configuration-if-content-and-signature-empty](https://github.com/lightrun-platform/lightrun-helm-chart/commit/cafa544)
 
 
 


### Added (5 changes)

- [system-config (#70)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4c7fe5e)


  Add System Configuration feature
  
  Introduce system configuration support for advanced Lightrun server settings. The feature allows providing a signed JSON config file through ConfigMap. Documentation available at docs/advanced/system_config.md
 

- [openai-admin-api-key-support (#67) (#68)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7127c0d)
 

- [keycloak-queue-name-to-backend-deployment-for-keycloak-events-feature (#62)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c8d0f51)
 

- [support-for-user-key-encryption (#58)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a42004d)
 

- [missing-params-for-supporting-keycloak-events-queue (#59)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/7c5764a)
 
 
 


### Removed (1 change)

- [hubspot-integration (#63)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4a12292)
 
 
 


### Deprecated (1 change)

- [standalone-nginx-and-old-approach-of-ingress-per-svc (#60)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2d9d378)
 
 
 
 

 


<a name="v3.17.0"></a>
## [v3.17.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.8...v3.17.0) - 2025-05-11



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.58.1-release.a4f3b6a620    |
| backend          | 1.58.1-release.a4f3b6a620    |
| data_streamer    | 4.54.1-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.58.1-release.a4f3b6a620    |
| keycloak         | 1.58.1-release.a4f3b6a620    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |




 
 


### Changed (3 changes)

- [upgrade data-streamer to 4.54.1-alpine-3.21.3-r0.… (#55)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/ba4f568)
 

- [chart docs minor fixes (#51)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2b30c51)
 

- [pod-resource-requests-of-backend-pod-to-fit-into-… (#50)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/74d623c)
 
 
 


### Added (2 changes)

- [keycloak-events-queue-in-rabbitmq (#47)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2863cf3)
 

- [Support lightrun_init_sys_api_key secret (#48)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e9533a0)
 
 
 
 

 


<a name="v3.16.8"></a>
## [v3.16.8](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.7...v3.16.8) - 2025-08-07



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.7-release.01d79cc4cd    |
| backend          | 1.57.7-release.01d79cc4cd    |
| data_streamer    | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.7-release.01d79cc4cd    |
| keycloak         | 1.57.7-release.01d79cc4cd    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 
 

 


<a name="v3.16.7"></a>
## [v3.16.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.6...v3.16.7) - 2025-07-28



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.6-release.28c0abba53    |
| backend          | 1.57.6-release.28c0abba53    |
| data_streamer    | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.6-release.28c0abba53    |
| keycloak         | 1.57.6-release.28c0abba53    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 
 

 


<a name="v3.16.6"></a>
## [v3.16.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.5...v3.16.6) - 2025-07-06



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.5-release.8e2c9a0d3d    |
| backend          | 1.57.5-release.8e2c9a0d3d    |
| data_streamer    | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.5-release.8e2c9a0d3d    |
| keycloak         | 1.57.5-release.8e2c9a0d3d    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 


### Removed (1 change)

- [the-option-to-configure-general-system-config-file-path](https://github.com/lightrun-platform/lightrun-helm-chart/commit/774a216)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (1 change)

- [helm-chart-validation-pipeline](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6664cd9)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.16.5"></a>
## [v3.16.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.4...v3.16.5) - 2025-05-28



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.4-release.55788b7735    |
| backend          | 1.57.4-release.55788b7735    |
| data_streamer    | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.4-release.55788b7735    |
| keycloak         | 1.57.4-release.55788b7735    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 


### Fixed (1 change)

- [chart-template-errors-in-backend (#83)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0881e57)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.16.4"></a>
## [v3.16.4](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.3...v3.16.4) - 2025-05-28



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.4-release.55788b7735    |
| backend          | 1.57.4-release.55788b7735    |
| data_streamer    | 4.55.0-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.4-release.55788b7735    |
| keycloak         | 1.57.4-release.55788b7735    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.8-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 


### Changed (2 changes)

- [keycloak-switch-to-statefulset (#81)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c9ce235)
 

- [bump-redis-to-7.2.8-alpine-3.21.3-r0.lr-0 (#77) (#78)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/6c2f377)
 
 
 


### Fixed (1 change)

- [cves-in-data-streamer-by-bumping-version-to-4.55.0-cp (#76)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2999495)
 
 
 
 

 


<a name="v3.16.3"></a>
## [v3.16.3](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.2...v3.16.3) - 2025-05-19



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.3-release.9168ae5ade    |
| backend          | 1.57.3-release.9168ae5ade    |
| data_streamer    | 4.54.1-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.3-release.9168ae5ade    |
| keycloak         | 1.57.3-release.9168ae5ade    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 


### Added (1 change)

- [system-config (#75)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/14432ee)
 
 
 
 

 


<a name="v3.16.2"></a>
## [v3.16.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.1...v3.16.2) - 2025-05-06



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.3-release.9168ae5ade    |
| backend          | 1.57.3-release.9168ae5ade    |
| data_streamer    | 4.54.1-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.3-release.9168ae5ade    |
| keycloak         | 1.57.3-release.9168ae5ade    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 
 

 


<a name="v3.16.1"></a>
## [v3.16.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.16.0...v3.16.1) - 2025-05-06



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.2-release.b6e255c052    |
| backend          | 1.57.2-release.b6e255c052    |
| data_streamer    | 4.54.1-alpine-3.21.3-r0.lr-0 |
| frontend         | 1.57.2-release.b6e255c052    |
| keycloak         | 1.57.2-release.b6e255c052    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 


### Changed (2 changes)

- [upgrade data-streamer to 4.54.1-alpine-3.21.3-r0.… (#57)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/c791396)
 

- [pod-resource-requests-of-backend-pod-to-fit-into-… (#52)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/99dbaf3)


  Co-authored-by: Tal Yitzhak <taly@lightrun.com>
 
 
 
 

 


<a name="v3.16.0"></a>
## [v3.16.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.15.1...v3.16.0) - 2025-04-27



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.57.1-release.e5e0c8e7c4    |
| backend          | 1.57.1-release.e5e0c8e7c4    |
| data_streamer    | 4.51-alpine-3.21.3-r0.lr-0   |
| frontend         | 1.57.1-release.e5e0c8e7c4    |
| keycloak         | 1.57.1-release.e5e0c8e7c4    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |


 
 


### Added (3 changes)

- [Support lightrun_init_sys_api_key secret (#48) (#49)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/95872b4)
 

- [documentation-for-setting-up-external-redis-with-redis-ent-operator-with-openshift (#45)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/83a5643)
 

- [documentation-for-system-diagnostics-k8s-api-enablement (#44)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1af8d5b)
 
 
 
 

 


<a name="v3.15.1"></a>
## [v3.15.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.15.0...v3.15.1) - 2025-04-22



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.56.2-release.36f0cd23dc    |
| backend          | 1.56.2-release.36f0cd23dc    |
| data_streamer    | 4.51-alpine-3.21.3-r0.lr-0   |
| frontend         | 1.56.2-release.36f0cd23dc    |
| keycloak         | 1.56.2-release.36f0cd23dc    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |
 
 
 

 


<a name="v3.15.0"></a>
## [v3.15.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.14.0...v3.15.0) - 2025-04-14



### Versions

| Image            | Tag                          |
|------------------|------------------------------|
| artifacts        | 1.56.1-release.2b70fb9fe6    |
| backend          | 1.56.1-release.2b70fb9fe6    |
| data_streamer    | 4.51-alpine-3.21.3-r0.lr-0   |
| frontend         | 1.56.1-release.2b70fb9fe6    |
| keycloak         | 1.56.1-release.2b70fb9fe6    |
| mysql            | 8.0.38                       |
| rabbitmq         | 3.12.14-alpine               |
| redis            | 7.2.7-alpine-3.21.3-r0.lr-0  |
| router           | 1.26.3-alpine-3.21.3-r0.lr-0 |
| standalone_nginx | stable-alpine-slim           |


 
 


### Changed (7 changes)

- [bumped-data-streamer-version (#43)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/19c76d3)
 

- [enable-the-router-nginx-stub-status (#41)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/2726534)
 

- [wait-for-rabbitmq-initcontainer-pass-username-and-password-as-env-vars (#34)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/9418edb)


  The chart-helper tag in the default values.yaml file was updated to 0.3.0-alpine-3.21.3-r0.lr-0 to accommodate the new changes.
 

- [bump-redis-to-7-2-7-alpine-3-21-3-r-0-lr-0 (#35)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/3e811b7)
 

- [bump-router-to-1-26-3-alpine-3-21-3-r-0-lr-0 (#36)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/e710774)
 

- [bump-chart-helper-to-0-2-0-alpine-3-21-3-r-0-lr-0 (#37)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/92eb5af)
 

- [bump-data-streamer-to-4-48-1-alpine-3-21-3-r-0-lr-0 (#38)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/264c753)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (1 change)

- [http-header-to-frontend-for-clickjacking-protection (#42)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a3e2744)
 
 
 


### Documentation (1 change)

- [abstract-documentation (#19)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/be1bc38)
 
 
 
 

 


<a name="v3.14.0"></a>
## [v3.14.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.13.1...v3.14.0) - 2025-03-30



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| artifacts        | 1.55.1-release.6f1f87ac95 |
| backend          | 1.55.1-release.6f1f87ac95 |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.55.1-release.6f1f87ac95 |
| keycloak         | 1.55.1-release.6f1f87ac95 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1.lr-0     |
| standalone_nginx | stable-alpine-slim        |




 
 


### Changed (2 changes)

- [keycloak-environment-variables-to-support-keycloak-26.1.4](https://github.com/lightrun-platform/lightrun-helm-chart/commit/bc41ad9)
 

- [bump-chart-helper-to-0-2-0 (#29)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4069a60)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (1 change)

- [override-download-endpoint-for-async-profiler-for-internal-mirror-purposes (#28)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/da34c54)
 
 
 
 

 


<a name="v3.13.1"></a>
## [v3.13.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.13.0...v3.13.1) - 2025-03-17



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.54.2-release.c4f1e2daa7 |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.54.2-release.c4f1e2daa7 |
| keycloak         | 1.54.2-release.c4f1e2daa7 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 


### Changed (1 change)

- [bump-chart-helper-to-0-2-0 (#29) (#30)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/a8b5507)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.13.0"></a>
## [v3.13.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.12.0...v3.13.0) - 2025-03-16



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.54.2-release.c4f1e2daa7 |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.54.2-release.c4f1e2daa7 |
| keycloak         | 1.54.2-release.c4f1e2daa7 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |






 
 


### Added (1 change)

- [Propose changes to support k8s system diagnostics (#21)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/1d03bf9)


  Having "serviceAccount.create: true" is a pre-requisite for this feature to work.
  Otherwise, setting "enabled" to true has no effect.
  When properly enabled, it creates a Role and RoleBinding.
  They allow the backend pod to request k8s API for data about the resources in Lightrun namespace.
  For the backend service account it also enforces mounting the token to the backend pod.
  It must be enabled with caution, because automountServiceAccountToken is not always allowed.
  Note: this parameter doesn't enable or disable the System Diagnostics feature itself.
  It only enables the k8s data collection.
 
 
 


### Changed (2 changes)

- [data-streamer version to 4.48.1](https://github.com/lightrun-platform/lightrun-helm-chart/commit/be66647)
 

- [replace-curl-with-wget-command-initcontainers](https://github.com/lightrun-platform/lightrun-helm-chart/commit/80e561b)
 
 
 
 

 


<a name="v3.12.0"></a>
## [v3.12.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.11.1...v3.12.0) - 2025-03-06



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.53.4-release.b1b8d149c9 |
| data_streamer    | rpk-4.47.1-alpine         |
| frontend         | 1.53.4-release.b1b8d149c9 |
| keycloak         | 1.53.4-release.b1b8d149c9 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |




 
 


### Added (1 change)

- [name-override-support-to-override-release-name (#15)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/f52f772)
 
 
 


### Changed (1 change)

- [bump-lightrun-redis-to-alpine-7-2-7-r-0 (#12)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/09f9953)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.11.1"></a>
## [v3.11.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.11.0...v3.11.1) - 2025-02-19



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.52.4-release.7ade04f7f5 |
| data_streamer    | rpk-4.45.1-alpine         |
| frontend         | 1.52.4-release.7ade04f7f5 |
| keycloak         | 1.52.4-release.7ade04f7f5 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.11.0"></a>
## [v3.11.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.10.2...v3.11.0) - 2025-02-16



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.52.3-release.b3d4b46f02 |
| data_streamer    | rpk-4.45.1-alpine         |
| frontend         | 1.52.3-release.b3d4b46f02 |
| keycloak         | 1.52.3-release.b3d4b46f02 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |




 
 


### Changed (1 change)

- [data streamer default tag to rpk-4.45.1-alpine (#7)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/baf649b)
 
 
 


### Deprecated (1 change)

- [api-keys-encryption (#3)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/b650b2c)


  Co-authored-by: Eliran Barooch <36511676+imeliran@users.noreply.github.com>
  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 


### Added (1 change)

- [keystore-password-when-enabling-tls-on-router-level (#6)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/5565333)
 
 
 
 

 


<a name="v3.10.2"></a>
## [v3.10.2](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.10.1...v3.10.2) - 2025-02-25



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.51.3-release.840a48f088 |
| data_streamer    | rpk-4.45.1                |
| frontend         | 1.51.3-release.840a48f088 |
| keycloak         | 1.51.3-release.840a48f088 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.10.1"></a>
## [v3.10.1](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.10.0...v3.10.1) - 2025-03-30



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.51.0-release.05d1da7dcc |
| data_streamer    | rpk-4.45.1                |
| frontend         | 1.51.0-release.05d1da7dcc |
| keycloak         | 1.51.0-release.05d1da7dcc |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.10.0"></a>
## [v3.10.0](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.13...v3.10.0) - 2025-03-30



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.51.0-release.05d1da7dcc |
| data_streamer    | rpk-4.37.0                |
| frontend         | 1.51.0-release.05d1da7dcc |
| keycloak         | 1.51.0-release.05d1da7dcc |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.13"></a>
## [v3.9.13](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.12...v3.9.13) - 2025-04-20



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.7-release.846df2025e |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.50.7-release.846df2025e |
| keycloak         | 1.50.7-release.846df2025e |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.12"></a>
## [v3.9.12](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.11...v3.9.12) - 2025-03-13



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.6-release.09f2987522 |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.50.6-release.09f2987522 |
| keycloak         | 1.50.6-release.09f2987522 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.11"></a>
## [v3.9.11](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.10...v3.9.11) - 2025-03-05



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.5-release.946fe1c442 |
| data_streamer    | rpk-4.48.1-alpine         |
| frontend         | 1.50.5-release.946fe1c442 |
| keycloak         | 1.50.5-release.946fe1c442 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.14-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 


### Changed (1 change)

- [bump-versions-in-lts-chart-version-3-9 (#24)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/0de9a93)
 
 
 
 

 


<a name="v3.9.10"></a>
## [v3.9.10](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.9...v3.9.10) - 2025-03-05



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.5-release.946fe1c442 |
| data_streamer    | rpk-4.47.1-alpine         |
| frontend         | 1.50.5-release.946fe1c442 |
| keycloak         | 1.50.5-release.946fe1c442 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.9"></a>
## [v3.9.9](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.8...v3.9.9) - 2025-02-12



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.5-release.946fe1c442 |
| data_streamer    | rpk-4.45.1-alpine         |
| frontend         | 1.50.5-release.946fe1c442 |
| keycloak         | 1.50.5-release.946fe1c442 |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.8"></a>
## [v3.9.8](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.7...v3.9.8) - 2025-02-11



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.4-release.e26f2633fb |
| data_streamer    | rpk-4.45.1-alpine         |
| frontend         | 1.50.4-release.e26f2633fb |
| keycloak         | 1.50.4-release.e26f2633fb |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.7-r0           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 


### Changed (1 change)

- [bump-lightrun-redis-to-alpine-7-2-7-r-0 (#13)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/4d4aef2)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.9.7"></a>
## [v3.9.7](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.6...v3.9.7) - 2025-02-09



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.4-release.e26f2633fb |
| data_streamer    | rpk-4.45.1-alpine         |
| frontend         | 1.50.4-release.e26f2633fb |
| keycloak         | 1.50.4-release.e26f2633fb |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 


### Changed (1 change)

- [bump-datastreamer-tag-to-rpk-4-45-1-alpine (#11)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/d8ae605)


  Co-authored-by: eliranb <eliranb@lightrun.com>
 
 
 
 

 


<a name="v3.9.6"></a>
## [v3.9.6](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.5...v3.9.6) - 2025-02-06



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.4-release.e26f2633fb |
| data_streamer    | rpk-4.45.1                |
| frontend         | 1.50.4-release.e26f2633fb |
| keycloak         | 1.50.4-release.e26f2633fb |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 
 

 


<a name="v3.9.5"></a>
## [v3.9.5](https://github.com/lightrun-platform/lightrun-helm-chart/compare/v3.9.4...v3.9.5) - 2025-03-30



### Versions

| Image            | Tag                       |
|------------------|---------------------------|
| backend          | 1.50.1-release.ef66f0e08e |
| data_streamer    | rpk-4.45.1                |
| frontend         | 1.50.1-release.ef66f0e08e |
| keycloak         | 1.50.1-release.ef66f0e08e |
| mysql            | 8.0.38                    |
| rabbitmq         | 3.12.12-alpine            |
| redis            | alpine-7.2.5-r1           |
| router           | alpine-3.20.0-r1          |
| standalone_nginx | stable-alpine-slim        |
 
 


### Changed (1 change)

- [data streamer default tag to rpk-4.45.1-alpine (#7) (#10)](https://github.com/lightrun-platform/lightrun-helm-chart/commit/99d5d09)
 
 
 
 

 


<a name="v3.9.4"></a>
## v3.9.4 - 2025-03-30



### Versions

| Image               | Tag                      |
|---------------------|--------------------------|
| backend             | 1.50.1-release.ef66f0e08e |
| data_streamer       | rpk-4.37.0               |
| frontend            | 1.50.1-release.ef66f0e08e |
| keycloak            | 1.50.1-release.ef66f0e08e |
| mysql               | 8.0.38                   |
| rabbitmq            | 3.12.12-alpine           |
| redis               | alpine-7.2.5-r1          |
| router              | alpine-3.20.0-r1         |
| standalone_nginx    | stable-alpine-slim       |
 
 
 

 

 
