# 模式识别与图像处理期末展示

这是一个自包含的 Streamlit Web 应用，汇总 A1-A8 八次作业的图像处理、模式识别、分类、检测、自监督和生成模型演示。

## 本地运行

```bash
pip install -r requirements.txt
streamlit run combined_pr_app.py
```

## 部署

推荐部署到 Streamlit Community Cloud：

1. 将本仓库推送到 GitHub。
2. 打开 Streamlit Community Cloud 并选择本仓库。
3. Main file path 填写 `combined_pr_app.py`。
4. Python 依赖由 `requirements.txt` 安装。

> 说明：GitHub Pages 只能托管静态网页，不能运行 Streamlit/Python 后端，因此本项目需要部署到支持 Python 的平台。
