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
| Time          |2026-12-27 00:46:57 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/52033527713 ([Artifacts](https://github.com/php/php-src/actions/runs/52033527713/artifacts/17947475478))|
| Changeset  |https://github.com/php/php-src/compare/4760e126ca..2e561f652c|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39366|0.39583|0.00031|0.08%|0.39407|0.00%|0.39401|0.00%|3.985|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4760e126ca)|0.37783|0.37922|0.00032|0.08%|0.37831|-4.00%|0.37829|-3.99%|0.520|8.614|0.000|26.23 MB|
|[PHP - master](https://github.com/php/php-src/commit/2e561f652c)|0.37964|0.38074|0.00026|0.07%|0.38010|-3.54%|0.38009|-3.53%|0.571|8.614|0.000|26.24 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2e561f652c)|0.35050|0.35175|0.00032|0.09%|0.35107|-10.91%|0.35104|-10.90%|0.291|8.614|0.000|26.31 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67126|0.67317|0.00042|0.06%|0.67213|0.00%|0.67209|0.00%|0.370|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4760e126ca)|0.67229|0.67567|0.00067|0.10%|0.67312|0.15%|0.67290|0.12%|2.168|-7.514|0.000|26.39 MB|
|[PHP - master](https://github.com/php/php-src/commit/2e561f652c)|0.67334|0.67622|0.00047|0.07%|0.67389|0.26%|0.67380|0.25%|2.780|-8.614|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2e561f652c)|0.64510|0.65065|0.00076|0.12%|0.64586|-3.91%|0.64573|-3.92%|5.337|8.614|0.000|26.33 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.58733|0.59071|0.00086|0.15%|0.58885|0.00%|0.58880|0.00%|0.245|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4760e126ca)|0.58567|0.59182|0.00098|0.17%|0.58654|-0.39%|0.58626|-0.43%|3.631|7.931|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/2e561f652c)|0.58607|0.58965|0.00078|0.13%|0.58726|-0.27%|0.58709|-0.29%|1.704|7.166|0.000|26.35 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2e561f652c)|0.51498|0.52399|0.00127|0.25%|0.51574|-12.42%|0.51551|-12.45%|5.802|8.614|0.000|26.36 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44327|0.44620|0.00068|0.15%|0.44467|0.00%|0.44465|0.00%|0.264|0.000|1.000|26.80 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/4760e126ca)|0.44642|0.44989|0.00082|0.18%|0.44809|0.77%|0.44810|0.78%|0.211|-8.614|0.000|26.29 MB|
|[PHP - master](https://github.com/php/php-src/commit/2e561f652c)|0.44712|0.44993|0.00067|0.15%|0.44844|0.85%|0.44840|0.85%|0.129|-8.614|0.000|26.35 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/2e561f652c)|0.14269|0.14446|0.00031|0.22%|0.14330|-67.77%|0.14328|-67.78%|1.112|8.614|0.000|26.36 MB|
