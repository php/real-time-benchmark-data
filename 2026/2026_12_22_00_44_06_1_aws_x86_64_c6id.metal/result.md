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
| Time          |2026-12-22 00:44:06 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/50937772817 ([Artifacts](https://github.com/php/php-src/actions/runs/50937772817/artifacts/17499191532))|
| Changeset  |https://github.com/php/php-src/compare/b298182afd..640a2bf6d2|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39394|0.39651|0.00069|0.18%|0.39469|0.00%|0.39440|0.00%|1.634|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/b298182afd)|0.37954|0.38091|0.00028|0.07%|0.38009|-3.70%|0.38003|-3.65%|0.900|8.614|0.000|26.27 MB|
|[PHP - master](https://github.com/php/php-src/commit/640a2bf6d2)|0.37820|0.37969|0.00034|0.09%|0.37880|-4.03%|0.37874|-3.97%|0.502|8.614|0.000|26.21 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/640a2bf6d2)|0.34794|0.34888|0.00022|0.06%|0.34833|-11.74%|0.34831|-11.69%|0.703|8.614|0.000|26.28 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67219|0.68754|0.00368|0.55%|0.67460|0.00%|0.67310|0.00%|2.348|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/b298182afd)|0.67426|0.67674|0.00049|0.07%|0.67477|0.03%|0.67467|0.23%|2.172|-5.415|0.000|26.43 MB|
|[PHP - master](https://github.com/php/php-src/commit/640a2bf6d2)|0.67619|0.68002|0.00071|0.10%|0.67681|0.33%|0.67656|0.52%|2.927|-5.891|0.000|26.42 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/640a2bf6d2)|0.64922|0.65545|0.00125|0.19%|0.65007|-3.64%|0.64965|-3.48%|2.881|8.614|0.000|26.38 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58748|0.59127|0.00097|0.16%|0.58914|0.00%|0.58899|0.00%|0.352|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/b298182afd)|0.58636|0.58903|0.00056|0.09%|0.58712|-0.34%|0.58693|-0.35%|1.791|8.062|0.000|26.41 MB|
|[PHP - master](https://github.com/php/php-src/commit/640a2bf6d2)|0.58600|0.58920|0.00072|0.12%|0.58692|-0.38%|0.58678|-0.38%|1.601|7.938|0.000|26.40 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/640a2bf6d2)|0.51574|0.51828|0.00048|0.09%|0.51653|-12.32%|0.51639|-12.33%|1.951|8.614|0.000|26.41 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44345|0.44627|0.00062|0.14%|0.44455|0.00%|0.44449|0.00%|0.837|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/b298182afd)|0.44878|0.49134|0.00580|1.28%|0.45147|1.56%|0.45067|1.39%|6.896|-8.614|0.000|26.42 MB|
|[PHP - master](https://github.com/php/php-src/commit/640a2bf6d2)|0.44681|0.44983|0.00073|0.16%|0.44839|0.87%|0.44828|0.85%|-0.002|-8.614|0.000|26.41 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/640a2bf6d2)|0.14390|0.14526|0.00027|0.19%|0.14434|-67.53%|0.14426|-67.54%|1.255|8.614|0.000|26.42 MB|
