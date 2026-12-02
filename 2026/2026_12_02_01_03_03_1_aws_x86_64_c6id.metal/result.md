### AWS x86_64 (c6id.metal)

|  Attribute    |     Value      |
|---------------|----------------|
| Environment   |aws|
| Instance type |c6id.metal|
| Architecture  |x86_64|
| CPU           |Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz, 64 cores @ 2900 MHz|
| CPU settings  |disabled deeper C-states, disabled turbo boost, disabled hyper-threading|
| RAM           |251 GB|
| Kernel        |6.18.56-125.164.amzn2023.x86_64|
| OS            |Amazon Linux 2023.12.20261026|
| GCC           |14.2.1|
| Binary layout strategy |none|
| Time          |2026-12-02 01:03:03 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/46783866579 ([Artifacts](https://github.com/php/php-src/actions/runs/46783866579/artifacts/15560705790))|
| Changeset  |https://github.com/php/php-src/compare/6e2ef1b329..6092e93413|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39736|0.40017|0.00061|0.15%|0.39793|0.00%|0.39769|0.00%|2.095|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e2ef1b329)|0.38115|0.38278|0.00033|0.09%|0.38179|-4.06%|0.38178|-4.00%|0.876|8.614|0.000|25.91 MB|
|[PHP - master](https://github.com/php/php-src/commit/6092e93413)|0.38298|0.38406|0.00024|0.06%|0.38344|-3.64%|0.38345|-3.58%|0.426|8.614|0.000|25.94 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6092e93413)|0.35270|0.35367|0.00024|0.07%|0.35308|-11.27%|0.35304|-11.23%|0.597|8.614|0.000|26.46 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67678|0.68042|0.00061|0.09%|0.67757|0.00%|0.67734|0.00%|2.336|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e2ef1b329)|0.67794|0.68193|0.00058|0.08%|0.67865|0.16%|0.67856|0.18%|3.927|-7.559|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/6092e93413)|0.68625|0.68798|0.00031|0.04%|0.68677|1.36%|0.68675|1.39%|1.233|-8.614|0.000|26.49 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6092e93413)|0.65552|0.65765|0.00041|0.06%|0.65623|-3.15%|0.65620|-3.12%|0.889|8.614|0.000|26.42 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59056|0.59664|0.00096|0.16%|0.59230|0.00%|0.59226|0.00%|2.074|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e2ef1b329)|0.58930|0.59585|0.00118|0.20%|0.59068|-0.27%|0.59034|-0.32%|3.304|7.256|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/6092e93413)|0.59147|0.59863|0.00113|0.19%|0.59235|0.01%|0.59204|-0.04%|3.893|0.358|0.720|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6092e93413)|0.51817|0.52111|0.00053|0.10%|0.51903|-12.37%|0.51891|-12.38%|2.319|8.614|0.000|26.32 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44329|0.44688|0.00068|0.15%|0.44466|0.00%|0.44466|0.00%|0.403|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/6e2ef1b329)|0.45676|0.47071|0.00187|0.41%|0.45837|3.08%|0.45813|3.03%|6.041|-8.614|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/6092e93413)|0.45139|0.45450|0.00065|0.14%|0.45279|1.83%|0.45273|1.81%|0.256|-8.614|0.000|26.39 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/6092e93413)|0.14893|0.15288|0.00073|0.49%|0.14948|-66.38%|0.14933|-66.42%|4.217|8.614|0.000|26.32 MB|
