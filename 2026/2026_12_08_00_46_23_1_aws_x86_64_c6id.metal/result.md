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
| Time          |2026-12-08 00:46:23 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/47956654794 ([Artifacts](https://github.com/php/php-src/actions/runs/47956654794/artifacts/16123402619))|
| Changeset  |https://github.com/php/php-src/compare/70841cd5a2..aa889ab3c4|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39699|0.39960|0.00086|0.22%|0.39797|0.00%|0.39745|0.00%|0.571|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70841cd5a2)|0.38015|0.38151|0.00030|0.08%|0.38065|-4.35%|0.38061|-4.24%|0.548|8.614|0.000|25.93 MB|
|[PHP - master](https://github.com/php/php-src/commit/aa889ab3c4)|0.38091|0.38220|0.00028|0.07%|0.38154|-4.13%|0.38156|-4.00%|0.099|8.614|0.000|25.92 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/aa889ab3c4)|0.35012|0.35135|0.00029|0.08%|0.35066|-11.89%|0.35062|-11.78%|0.500|8.614|0.000|25.92 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67614|0.67811|0.00053|0.08%|0.67679|0.00%|0.67658|0.00%|0.838|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70841cd5a2)|0.67922|0.68407|0.00067|0.10%|0.67996|0.47%|0.67986|0.48%|4.860|-8.614|0.000|26.45 MB|
|[PHP - master](https://github.com/php/php-src/commit/aa889ab3c4)|0.68329|0.68594|0.00052|0.08%|0.68414|1.09%|0.68413|1.11%|1.014|-8.614|0.000|26.44 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/aa889ab3c4)|0.64927|0.65453|0.00074|0.11%|0.65022|-3.92%|0.65007|-3.92%|4.262|8.614|0.000|26.43 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59030|0.59444|0.00100|0.17%|0.59189|0.00%|0.59182|0.00%|0.601|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70841cd5a2)|0.59021|0.59293|0.00053|0.09%|0.59099|-0.15%|0.59087|-0.16%|2.104|5.112|0.000|26.45 MB|
|[PHP - master](https://github.com/php/php-src/commit/aa889ab3c4)|0.58969|0.59239|0.00052|0.09%|0.59037|-0.26%|0.59032|-0.25%|2.184|7.545|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/aa889ab3c4)|0.51763|0.52016|0.00052|0.10%|0.51843|-12.41%|0.51830|-12.42%|1.452|8.614|0.000|26.30 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44327|0.45061|0.00123|0.28%|0.44485|0.00%|0.44467|0.00%|2.479|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/70841cd5a2)|0.44836|0.45191|0.00071|0.16%|0.44978|1.11%|0.44978|1.15%|0.536|-8.310|0.000|26.45 MB|
|[PHP - master](https://github.com/php/php-src/commit/aa889ab3c4)|0.44865|0.45213|0.00069|0.15%|0.45036|1.24%|0.45027|1.26%|0.490|-8.373|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/aa889ab3c4)|0.14795|0.15063|0.00052|0.35%|0.14861|-66.59%|0.14852|-66.60%|2.979|8.614|0.000|26.30 MB|
