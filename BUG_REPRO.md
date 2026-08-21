# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

北侧验证航路容量为 1，两次同时发起的预留都返回成功，最终两架采样机被安排进同一受限空域。请修复并发容量控制，使检查和占用成为不可分割的操作，并保持 usage 不超过上限。

## 含 Bug 版本

- 仓库：vance1028/ashfallcorridor-17
- 仓库地址：https://github.com/vance1028/ashfallcorridor-17.git
- parent SHA：d1c7b28e987be7d7f081b4b7f9e4b40c19f4aad7

## 复现步骤

```bash
git clone -- https://github.com/vance1028/ashfallcorridor-17.git bug-repro
cd bug-repro
git checkout --detach d1c7b28e987be7d7f081b4b7f9e4b40c19f4aad7
go test ./internal/service -run ^TestConcurrentLaneCapacityDoesNotOversubscribe$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestConcurrentLaneCapacityDoesNotOversubscribe$ -count=1
fatal error: concurrent map writes

goroutine 10 [running]:
internal/runtime/maps.fatal({0x69050e?, 0x0?})
	/usr/local/go/src/runtime/panic.go:1181 +0x18
ashfall-corridor-control/internal/airspace.(*Capacity).Reserve(0x2fd3b35b6620, {0x2fd3b3528f50, 0xe}, 0x6a22c8?, 0x0?)
	/app/internal/airspace/runtime.go:90 +0x393
ashfall-corridor-control/internal/service.(*VolcanicControl).ReserveLane(0x2fd3b3528f40?, {0x68b508?, 0x0?}, {0x68a664?, 0x0?}, 0x1)
	/app/internal/service/plume_control.go:89 +0xeb
ashfall-corridor-control/internal/service_test.TestConcurrentLaneCapacityDoesNotOversubscribe.func1()
	/app/internal/service/plume_control_contract_test.go:313 +0x72
created by ashfall-corridor-control/internal/service_test.TestConcurrentLaneCapacityDoesNotOversubscribe in goroutine 8
	/app/internal/service/plume_control_contract_test.go:310 +0x366
FAIL	ashfall-corridor-control/internal/service	0.006s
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
$ go test ./internal/service -run ^TestConcurrentLaneCapacityDoesNotOversubscribe$ -count=1
--- FAIL: TestConcurrentLaneCapacityDoesNotOversubscribe (0.01s)
    plume_control_contract_test.go:325: successes=2 used=1
FAIL
FAIL	ashfall-corridor-control/internal/service	0.159s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

容量为 1 的航路并发预留至多成功一次且 usage 不超限；race 定向和回归通过。
