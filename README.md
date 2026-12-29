[简体中文](README.md) | [English](README_EN.md)

> 工程压缩包：`碳循科研工作台-3.3.1.zip`。下文中的相对路径（如 `docs/...`、`mini/`）均对应解压后 `CarbonLab-dev/` 目录内的位置。

---

# 碳循 · 有机合成有害副产物无害化处理与资源化利用智能决策系统

科研原型 v3.3.1，简体中文。支持本地网页和微信小程序源码。无需 GPU、付费接口或密钥。训练数据与模拟工艺参数完全分离。严禁以输出代替监测、工艺设计、安全审核或排放许可。

## 用 Mac 启动

统一使用本目录的 start.command。联合优化入口为「演示联合优化.command」，两者共用同一份计算代码、工作台与本机数据库。历史交付包请保留作备份。见 [修复说明和复核口径](docs/联合优化与实验闭环.md)。

1. 解压完整工程，安装 Python 3.12。终端输入 cd 和空格，将解压后的工程目录拖进终端并回车。
2. 运行 bash start.command。首次联网安装，随后默认仅监听本机。脚本优先使用 8000 端口，若已被占用则自动选用空闲端口。服务就绪后 Mac 会尝试打开页面，也可访问终端显示的完整版地址。微信联调时请将 mini/app.js 中的端口与本次服务保持一致。保持终端开启。停止用 Ctrl+C。不要直接打开 web/index.html。
3. Windows 在目录中执行 py -3.12 -m venv .venv，然后依次执行 .venv\Scripts\python.exe -m pip install -r requirements.txt 和 .venv\Scripts\python.exe -m uvicorn api:app。
4. 点击计算并生成报告。默认模拟批次的 B 路线合格目标物 0.637 kg，净能量 −10 MJ，净收益 3 元。取消 B 的安全审核再计算，B 应被排除。点击新建自录批次清空样例。没有处理数据时勾选仅筛查组成。打印可选另存 PDF，完整数据用 JSON。历史保存最近 30 份输入，重算使用当前模型。
5. 原单文件互动演示保留在 index.html 与 /legacy。该页仅适合教学。新的主程序由 api.py 提供服务。解压包附带 Git 历史包时可用 git clone -b feature/decision-lab history.bundle carbon-dev 另建开发目录。

## 微信小程序

启动同一后端，用微信开发者工具导入 mini 文件夹。touristappid 为游客占位，仅在本地调试使用，若工具要求请使用自己的测试号。模拟器请求 mini/app.js 的 http://127.0.0.1:8000，开发期仅在本机测试时跳过合法域名校验。若出现代理故障，核对本机回环地址。可切换已知组成和四个反应模板，录入多组分，查看结构、风险和四条路线，复制 JSON 到剪贴板。高级权重、历史、打印、完整来源与效应编辑使用网页。模拟器、真机和发布流程尚未验收。真机的回环地址指向手机自身。正式使用必须先部署有鉴权的 HTTPS 后端、配置合法域名与真实 AppID、开启域名校验并完成审核。不要将当前开发服务直接暴露到公网。无需为试用购买服务。

## 接口与复现

- GET /api/config 提供名称库、模板、模型指标和完整模拟输入。GET /api/structure?q=CCO 返回结构 PNG 的 base64、分子式、摩尔质量及筛查。GET /api/predict?smiles=CCO 独立推理。特殊字符请 URL 编码。
- POST /api/analyze 接收 example.json 同结构 JSON，返回 case、molecules、candidates、risks、methods、paths、rows、picks、metrics、sources。无路线传空数组。首行为目标物。错误返回 422 和 detail。http://127.0.0.1:8000/docs 可试调。示例命令 curl -H 'Content-Type: application/json' --data-binary @example.json http://127.0.0.1:8000/api/analyze
- 激活环境 source .venv/bin/activate。python qsar.py CCO 独立推理。python train.py 自动下载并校验数据，重建 models 下两个文件。先备份已有模型，训练后重启服务。仅加载可信 joblib，禁止使用陌生权重。python case_report.py 重算案例。
- python -m unittest discover -s tests -v 覆盖核心与接口。可选 Node 20+ 执行 node test.mjs。浏览器验收另装 playwright 和 Chromium，运行 bash tests/browser.sh，或设置 CHROME 为已有浏览器路径。包含 Node 模拟微信接口的联调，不等同微信原生渲染。
- Python 3.12 + RDKit 负责校验与绘图，scikit-learn 负责分类，FastAPI 统一校验，静态网页和微信分别消费相同 JSON。基础计算可离线复算，实测记录与项目快照使用本机 SQLite。API 无用户鉴权，默认本机信任边界。访问日志可能记录结构查询，机密研究数据请在受控环境使用。

## 研究资料

查看 docs/研究手册.md、docs/验证方案.md、docs/记录模板.csv、docs/案例.md、models/metrics.json、PROGRESS.md。知识库在 knowledge.py 中。每次增加物质需要复核名称、结构、来源与介质适用性，不能只扩大排序白名单。

## 实测数据与验证

将 docs/实测导入.csv 复制为 data/observations.csv。每行一个独立批次的汇总，batch 是全局批次号，source 是原始记录编号，method、device、matrix 分别为检测方法、装置和基质，target 为目标物，route 为 B 或 D。体积 L、浓度 mg/L、残余和回收液 kg、纯度及规格为百分数，qualified 填 1 或 0，origin 填实测。未检出或缺测暂不导入。技术复测先按预定规则汇总。保留原始谱图和完整记录模板。

- .venv/bin/python study.py import data/observations.csv 事务导入，重复批次、路线、目标组合会回滚。
- .venv/bin/python study.py list 查看本地 SQLite 记录和计算结果。
- .venv/bin/python study.py evaluate 运行探索性验证。每次新增批次后重新计算。请在单一研究范围内使用，混合装置或路线时会停止。详见 EXPERIMENT_DESIGN.md。
- D 资源总价值含余热收入，heat_value 仅用于列明其中余热部分。回收品不合格时只允许填写可核查的余热收入。
