# docker-app · Python 工程化脚手架

简体中文

一个最小化的 Python 项目模板，演示如何用 **Makefile** 统一管理依赖安装、代码格式化、静态检查和单元测试，便于接入 CI/CD 和容器化流程。

## 项目结构

| 文件 | 说明 |
| --- | --- |
| `funcs.py` | 业务函数（示例：`add` 加法函数） |
| `main.py` | 程序入口 |
| `test_main.py` | 基于 pytest 的单元测试 |
| `requirements.txt` | 依赖：pylint、pytest、pytest-cov、black |
| `Makefile` | 常用命令封装 |

## 常用命令

```bash
make install   # 升级 pip 并安装依赖
make format    # 使用 black 格式化代码
make lint      # 使用 pylint 进行静态检查
make test      # 使用 pytest 运行测试并统计覆盖率
make all       # 依次执行 install、lint、test
```
