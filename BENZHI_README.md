# BENZHI_README

## 项目说明

- 项目：vance1028/ashfallcorridor-17
- 项目用途：面向火山灰航空风险的监测、预报与机场运行协调后端，使用 Go 1.26、PostgreSQL 16 和 pgx。系统覆盖空域协调员登录与可撤销会话、火山灰观测站登记、传感器证书审批、灰云通告、验证航班、飞行窗口、跑道清障、灰云数据分片封存、航空告警、审计链和后台重试。
- Go 工具链：`golang:1.26`
- 前端工具链：无

## 标准构建、运行和测试命令

进入容器后执行：

```bash
# 编译
cd '/app' && GOTOOLCHAIN=local go build ./...

# 启动
cd '/app' && GOTOOLCHAIN=local go run ./cmd/server

# 测试
cd '/app' && GOTOOLCHAIN=local go test ./...
```

## Docker 构建和进入容器

```bash
chmod +x build_benzhi_docker.sh
./build_benzhi_docker.sh benzhi-task-317-amd64 linux/amd64
./build_benzhi_docker.sh benzhi-task-317-arm64 linux/arm64
docker run -it benzhi-task-317-amd64:latest
docker run -it --platform linux/arm64 benzhi-task-317-arm64:latest
```

## 题目验证命令

1. 预期退出码 0：`go test ./internal/service -run ^TestConcurrentLaneCapacityDoesNotOversubscribe$ -count=1`
2. 预期退出码 0：`GOTOOLCHAIN=local go build -buildvcs=false ./... && GOTOOLCHAIN=local go vet ./...`

## Bug 复现

Bug 现象、触发步骤和完整错误信息见 `BUG_REPRO.md`。
