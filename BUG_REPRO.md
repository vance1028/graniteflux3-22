# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一个只允许尝试一次的批处理任务失败后，同一个处理器执行后续未设置上限的任务时也只尝试一次，原本第三次可成功的任务被提前判失败。请先不要修改代码，调查任务级配置为何会影响后续任务并给出证据。

## 含 Bug 版本

- 仓库：vance1028/graniteflux3-22
- 仓库地址：https://github.com/vance1028/graniteflux3-22.git
- parent SHA：56bf2a3382444cb07a00bce7f8687145b5cbcd28

## 复现步骤

```bash
git clone -- https://github.com/vance1028/graniteflux3-22.git bug-repro
cd bug-repro
git checkout --detach 56bf2a3382444cb07a00bce7f8687145b5cbcd28
go test ./internal/worker -run "^TestBatchAttemptLimitDoesNotAffectTheNextJob$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/worker -run "^TestBatchAttemptLimitDoesNotAffectTheNextJob$" -count=1 -v
=== RUN   TestBatchAttemptLimitDoesNotAffectTheNextJob
2026/08/18 11:24:44 ERROR batch job failed batch_id=short attempts=1 duration=7.165µs error="operation failed after 1 attempts: temporary"
2026/08/18 11:24:44 ERROR batch job failed batch_id=long attempts=1 duration=1.01µs error="operation failed after 1 attempts: temporary"
    lifecycle_contract_test.go:33: operation failed after 1 attempts: temporary
--- FAIL: TestBatchAttemptLimitDoesNotAffectTheNextJob (0.00s)
FAIL
FAIL	environment-sample-platform/internal/worker	0.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/worker -run "^TestBatchAttemptLimitDoesNotAffectTheNextJob$" -count=1 -v
=== RUN   TestBatchAttemptLimitDoesNotAffectTheNextJob
2026/08/18 11:29:14 ERROR batch job failed batch_id=short attempts=1 duration=2.874399ms error="operation failed after 1 attempts: temporary"
2026/08/18 11:29:14 ERROR batch job failed batch_id=long attempts=1 duration=167.804µs error="operation failed after 1 attempts: temporary"
    lifecycle_contract_test.go:33: operation failed after 1 attempts: temporary
--- FAIL: TestBatchAttemptLimitDoesNotAffectTheNextJob (0.02s)
FAIL
FAIL	environment-sample-platform/internal/worker	0.313s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

准确定位共享重试策略被原地修改的路径，证明先执行短上限任务会改变后续任务的实际尝试次数。
结论必须包含具体 Go 文件、具体符号、错误行为及其导致题面症状的完整因果机制，并提供实际代码阅读或定向复现证据。
先不要修改代码；目标仓库必须保持零改动，不得用猜测、泛化描述或修复方案代替根因证据。
