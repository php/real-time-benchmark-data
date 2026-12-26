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
| Time          |2026-12-26 00:44:09 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/51872603361 ([Artifacts](https://github.com/php/php-src/actions/runs/51872603361/artifacts/17883833510))|
| Changeset  |https://github.com/php/php-src/compare/4a61f3a85b..4760e126ca|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39753|0.39961|0.00069|0.17%|0.39818|0.00%|0.39788|0.00%|1.166|0.000|1.000|26.73 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4a61f3a85b)|0.38228|0.38370|0.00031|0.08%|0.38283|-3.85%|0.38281|-3.79%|0.626|8.614|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/4760e126ca)|0.38169|0.38320|0.00029|0.08%|0.38210|-4.04%|0.38207|-3.97%|1.451|8.614|0.000|26.27 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4760e126ca)|0.35518|0.35688|0.00035|0.10%|0.35618|-10.55%|0.35615|-10.49%|-0.114|8.614|0.000|26.34 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67717|0.72125|0.00662|0.97%|0.67947|0.00%|0.67801|0.00%|5.671|0.000|1.000|26.88 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4a61f3a85b)|0.67864|0.68119|0.00054|0.08%|0.67941|-0.01%|0.67928|0.19%|1.140|-6.125|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/4760e126ca)|0.67829|0.68419|0.00116|0.17%|0.67900|-0.07%|0.67864|0.09%|3.748|-4.843|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4760e126ca)|0.64855|0.66249|0.00208|0.32%|0.64950|-4.41%|0.64907|-4.27%|5.405|8.614|0.000|26.35 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59062|0.59451|0.00093|0.16%|0.59250|0.00%|0.59240|0.00%|0.129|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4a61f3a85b)|0.58929|0.59491|0.00091|0.15%|0.59015|-0.40%|0.58994|-0.42%|3.408|7.911|0.000|26.31 MB|
|[PHP - master](https://github.com/php/php-src/commit/4760e126ca)|0.58946|0.59282|0.00075|0.13%|0.59063|-0.31%|0.59043|-0.33%|1.250|7.545|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4760e126ca)|0.51890|0.52083|0.00035|0.07%|0.51957|-12.31%|0.51956|-12.30%|1.028|8.614|0.000|26.38 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44347|0.44849|0.00090|0.20%|0.44473|0.00%|0.44453|0.00%|1.829|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4a61f3a85b)|0.44732|0.44981|0.00062|0.14%|0.44848|0.84%|0.44845|0.88%|0.106|-8.435|0.000|26.31 MB|
|[PHP - master](https://github.com/php/php-src/commit/4760e126ca)|0.44695|0.45024|0.00073|0.16%|0.44830|0.80%|0.44837|0.86%|0.401|-8.393|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/4760e126ca)|0.14289|0.14374|0.00023|0.16%|0.14334|-67.77%|0.14339|-67.74%|-0.438|8.614|0.000|26.38 MB|
