# delivery-followup-agent
供应商交期跟单智能体｜智能体基础课程结课实验

## 项目简介
本项目是智能体基础课程综合结课实验，单机可运行，实现供应链场景供应商交期跟单智能体。支持用户自然语言输入，完成意图识别、槽位提取、交期校验、交付风险判断、跟进话术生成，模拟自动跟单业务流程，**无需调用外部大模型 API**。

## 运行环境
- 操作系统：Windows
- Python：3.10 及以上
- 项目本地路径：D:\lab

## 目录结构
delivery-followup-agent/
├── src/                # 智能体核心逻辑代码
├── prompts/            # 提示词模板
├── docs/screenshots/   # 运行截图、报错日志
├── requirements.txt    # 依赖清单
└── main.py             # 程序入口

## 启动流程
1. 解压工程压缩包
2. 在项目根目录创建并激活 Python 虚拟环境
3. 安装依赖
```powershell
pip install -r requirements.txt
4. 运行主程序
python main.py

## 实验调试记录

1. 开发调试阶段遇到输出不稳定、JSON 解析、Pydantic 校验失败等问题，代码增加了文本清洗、字段默认兜底容错逻辑。
2. Git 命令行推送受网络影响失败，网页上传压缩包首次出现 400 错误，重试后提交成功。
3. 工程内附带全部运行截图、异常日志，作为实验佐证。

## 仓库地址

https://github.com/SamirXueFCIPS/delivery-followup-agent
