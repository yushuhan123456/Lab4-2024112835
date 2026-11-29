# Lab4-2024112835

开源软件开发实践 Lab4 的 GitHub Actions CI 项目。

## 项目说明

- 题目：Lab2 第 4 题，计算排序后相邻元素的最大差值。
- 主程序：`src/main/java/Solution4.java`
- 单元测试：`src/test/java/L2024112835_4_Test.java`
- 自动化测试：`.github/workflows/tests.yml`

## 本地运行

```powershell
mvn test
```

推送代码到 `main` 后，GitHub Actions 会自动运行全部单元测试。
