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
| Time          |2026-12-28 00:48:30 UTC|
| Job details  |https://github.com/php/php-src/actions/runs/52197520920 ([Artifacts](https://github.com/php/php-src/actions/runs/52197520920/artifacts/18012966522))|
| Changeset  |https://github.com/php/php-src/compare/2e561f652c..88b531e3a4|

### Laravel 12.11.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.39749|0.40004|0.00073|0.18%|0.39823|0.00%|0.39796|0.00%|1.329|0.000|1.000|26.26 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2e561f652c)|0.38316|0.38451|0.00027|0.07%|0.38366|-3.66%|0.38364|-3.60%|0.668|8.614|0.000|26.26 MB|
|[PHP - master](https://github.com/php/php-src/commit/88b531e3a4)|0.38193|0.38296|0.00022|0.06%|0.38247|-3.96%|0.38251|-3.88%|0.008|8.614|0.000|26.26 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/88b531e3a4)|0.35604|0.35799|0.00043|0.12%|0.35694|-10.37%|0.35687|-10.32%|0.377|8.614|0.000|26.34 MB|

### Symfony 2.8.0 demo app - 50 iterations, 50 warmups, 100 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.67673|0.70710|0.00570|0.84%|0.67951|0.00%|0.67749|0.00%|3.331|0.000|1.000|26.87 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2e561f652c)|0.67935|0.68801|0.00123|0.18%|0.68011|0.09%|0.67983|0.34%|5.597|-6.104|0.000|26.38 MB|
|[PHP - master](https://github.com/php/php-src/commit/88b531e3a4)|0.68023|0.68336|0.00063|0.09%|0.68092|0.21%|0.68072|0.48%|1.982|-6.249|0.000|26.38 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/88b531e3a4)|0.65312|0.65499|0.00037|0.06%|0.65370|-3.80%|0.65360|-3.53%|1.177|8.614|0.000|26.33 MB|

### Wordpress 6.9 main page - 50 iterations, 20 warmups, 20 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.59056|0.59431|0.00089|0.15%|0.59240|0.00%|0.59228|0.00%|0.210|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2e561f652c)|0.58969|0.59289|0.00066|0.11%|0.59072|-0.28%|0.59061|-0.28%|1.710|7.559|0.000|26.30 MB|
|[PHP - master](https://github.com/php/php-src/commit/88b531e3a4)|0.58957|0.59316|0.00071|0.12%|0.59049|-0.32%|0.59028|-0.34%|1.823|7.731|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/88b531e3a4)|0.51888|0.52097|0.00053|0.10%|0.51965|-12.28%|0.51952|-12.29%|0.892|8.614|0.000|26.38 MB|

### bench.php - 50 iterations, 20 warmups, 2 requests (sec)

|     PHP     |     Min     |     Max     |    Std dev   | Rel std dev % |  Mean  | Mean diff % |   Median   | Median diff % | Skewness |  Z-stat  | P-value |     Memory    |
|-------------|-------------|-------------|--------------|---------------|--------|-------------|------------|---------------|----------|----------|---------|---------------|
|[PHP - baseline@d5f6e56](https://github.com/php/php-src/commit/d5f6e56610)|0.44346|0.44640|0.00062|0.14%|0.44475|0.00%|0.44466|0.00%|0.454|0.000|1.000|26.82 MB|
|[PHP - previous master](https://github.com/php/php-src/commit/2e561f652c)|0.44735|0.45041|0.00060|0.13%|0.44850|0.84%|0.44842|0.84%|0.524|-8.614|0.000|26.30 MB|
|[PHP - master](https://github.com/php/php-src/commit/88b531e3a4)|0.44706|0.45057|0.00069|0.15%|0.44867|0.88%|0.44861|0.89%|0.171|-8.614|0.000|26.36 MB|
|[PHP - master (JIT)](https://github.com/php/php-src/commit/88b531e3a4)|0.14285|0.14381|0.00022|0.16%|0.14326|-67.79%|0.14325|-67.78%|0.283|8.614|0.000|26.38 MB|
